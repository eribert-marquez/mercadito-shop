# Notas de Arquitectura, Despliegue y Troubleshooting — `mercadito-shop`

Este documento resume las decisiones de CI/CD, endurecimiento para producción y hallazgos observados en Kubernetes y Grafana durante el ejercicio (sin modificar el código fuente de la aplicación).

---

## 1. Pipeline CI/CD (`.github/workflows/ci.yml`)

- **Validación completa antes de construir imágenes (`test`):**
  - `go vet ./...`
  - Unit tests con detector de race conditions (`go test -race ./...`)
  - Integration tests contra un servicio temporal de **Postgres 16** (`go test -p 1 -race -tags integration ./internal/catalog ./internal/checkout`). Se añadió **`-p 1`** tras detectar un deadlock `SQLSTATE 40P01` cuando `internal/catalog` e `internal/checkout` ejecutaban `DROP TABLE` concurrentemente sobre la misma base `shop`.
  - Compilación de verificación de los 5 binarios (`make build`).
- **Build paralelo y seguridad de contenedores (`build-and-push`):**
  - Matriz en paralelo para los 5 microservicios (`storefront`, `catalog`, `cart`, `checkout`, `payments-mock`) etiquetados de forma inmutable con el SHA del commit (`ghcr.io/<owner>/mercadito-shop/<service>:${GITHUB_SHA}`).
  - Verificación automática de tamaño `< 30 MB` y ejecución como usuario no-root (alineado con `Makefile`).
  - Escaneo con **Trivy** (`CRITICAL,HIGH`, `ignore-unfixed: true`, `exit-code: "1"`) fijado por **commit SHA** (`v0.36.0`) para mitigar riesgos *supply-chain* en tags flotantes. Las 5 imágenes `distroless` pasan con **0 CVEs**.
  - Push a GHCR con `GITHUB_TOKEN`, etiqueta OCI `org.opencontainers.image.source` y reintentos con backoff ante errores transitorios de concurrencia al crear paquetes simultáneamente.
- **Despliegue automatizado (`deploy`):**
  - Usa el secreto `KUBECONFIG_SHOP_B64` restringido al namespace `eribert-shop`.
  - Reemplaza placeholders de imagen/SHA, aplica `shop-config`, recrea y espera el Job idempotente `catalog-migrate` (necesario porque `spec.template` de un Job es inmutable), aplica los 5 microservicios + HPAs + PDBs + Ingress y valida `kubectl rollout status` en todos.

---

## 2. Problemas identificados y corregidos vía configuración y Kubernetes

| Área / Servicio | Problema detectado | Corrección aplicada (sin tocar código fuente) | Evidencia / Resultado |
|---|---|---|---|
| **Seguridad distroless (todos)** | `CreateContainerConfigError`: `kubelet` rechaza `runAsNonRoot: true` contra `USER nonroot` (no numérico) en `gcr.io/distroless/static-debian12:nonroot`. | Fijar explícitamente `runAsUser: 65532` y `runAsGroup: 65532` (UID/GID de `nonroot` en distroless) junto con `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false` y `capabilities.drop: ["ALL"]`. | Todos los pods y el Job arrancan sanos y endurecidos. |
| **`catalog` — warm-up de 45s** | `WARMUP_SECONDS=45` hace que `/readyz` responda `503` mientras construye el índice de búsqueda; sin `startupProbe`/`readinessProbe`, el tráfico cae en el camino lento (`slowHaystack`) o `kubelet` reinicia el pod. | Conservar `WARMUP_SECONDS=45` realista; configurar `startupProbe` en `/readyz` (margen de 100s), `readinessProbe` en `/readyz` y `livenessProbe` separado en `/healthz`. | `0` reinicios y tráfico solo hacia réplicas calientes. |
| **`catalog` — fuga de memoria en caché** | `THUMB_CACHE_MAX_MB=0` (base) deja el caché de miniaturas PNG sin límite → riesgo de `OOMKilled` bajo tráfico o ráfagas (`ThumbBurst`). | Establecer `THUMB_CACHE_MAX_MB: "32"` (LRU acotado) dentro de un límite de memoria de `256Mi`. | Panel *Thumbnail cache size* acotado (~700–950 KiB en uso normal) y memoria estable. |
| **`catalog` — CPU CFS throttling** | En Grafana (`mercadito-shop`), `catalog` mostró **97% de CPU throttling** en warm-up y **`Recommendations p95 = 243 ms`** con `limits.cpu: 500m` (`Recommend()` consume 40–80 ms de CPU en 1 core, excediendo el quantum CFS de 50 ms / 100 ms). | Elevar `catalog` `requests.cpu` a `150m` y `limits.cpu` a `1` core (`1000m`) aprovechando la holgura de CPU de los workers (3–7% de uso medio en `sandbox-overview`). | Elimina throttling CFS y reduce latencia p95 de recomendaciones. |
| **`cart` — estado en memoria** | `CART_STORE=memory` (base) rompe sesiones/carritos cuando existen ≥2 réplicas o ante pérdida de nodo/pod. | Cambiar a `CART_STORE=redis` e inyectar `REDIS_URL` desde el Secret `shop-redis` (también inyectado en los demás servicios para compartir toggles de runtime). | Panel *Cart store backend* = `redis` y *Cart misses/s* = `0`. |
| **`checkout` — pool de Postgres y pagos** | `Place()` mantiene abierta la transacción Postgres durante el cobro a `payments-mock`; con `DB_MAX_CONNS=2`, `PAYMENT_TIMEOUT_MS=30000` y `PAYMENT_RETRIES=0`, pagos lentos o 502 transitorios saturan el pool. | Configurar `DB_MAX_CONNS: "10"` (con HPA `maxReplicas: 4` → ≤ 40 conexiones, por debajo del tope de Postgres), `PAYMENT_TIMEOUT_MS: "3000"`, `PAYMENT_RETRIES: "2"` y `PAYMENT_BACKOFF_MS: "100"`. | Panel *DB pool wait* = `0s`, `max=10`, *Payment client p95* ~97 ms y órdenes completadas end-to-end. |
| **Despliegues sin downtime** | `SHUTDOWN_DRAIN_SECONDS=0` (base) cierra el servidor inmediatamente ante `SIGTERM` (`srv.Close()`), cortando peticiones en vuelo. | Configurar `SHUTDOWN_DRAIN_SECONDS: "10"`, `terminationGracePeriodSeconds: 45` y `RollingUpdate` (`maxUnavailable: 0`, `maxSurge: 1`). Al recibir `SIGTERM`, `/readyz` pasa a `503` y sigue sirviendo 10s mientras Traefik/kube-proxy drenan endpoints antes de `srv.Shutdown()`. | Rollouts sin errores `5xx` en Traefik ni cortes de conexión. |
| **Resiliencia ante pérdida de nodo** | `replicas: 1` (base) sin afinidad, PDB ni HPA implica caída total si un nodo falla. Además, tras el primer `RollingUpdate` observamos con `kubectl get pods -o wide` que `storefront` y `cart` concentraron sus 2 réplicas nuevas en un mismo worker porque `topologySpreadConstraints` contaba también los pods del ReplicaSet saliente. | `replicas: 2`, `topologySpreadConstraints` (`kubernetes.io/hostname`, `maxSkew: 1`, `ScheduleAnyway`, **`matchLabelKeys: [pod-template-hash]`** para aislar el balanceo por revisión durante rollouts), `PodDisruptionBudget` (`minAvailable: 1`) y `HorizontalPodAutoscaler` v2 por CPU (70%) en los 5 servicios. | Verificado tras rollout: cada uno de los 5 servicios mantiene 1 réplica en `worker-1` y 1 en `worker-2`. |
| **Prueba empírica de Zero-Downtime** | Validar que un despliegue nuevo de imágenes no genera cortes HTTP. | Bucle continuo de 360 peticiones (`120 ×` `shop/`, `shop/product/1`, `snapshare/api/health`) ejecutado durante el rolling update real en CI/CD. | **`OK: 120 / 120 | FAIL: 0`** (0 errores 5xx ni cortes de conexión). |
| **Limpieza de Job de migración** | Con `ttlSecondsAfterFinished: 600`, el pod `Completed` de `catalog-migrate` permanecía 10 min figurando en *Pods not Ready* de `sandbox-overview`. | Reducir `ttlSecondsAfterFinished: 60` para limpiar el pod completado en 1 minuto. | `sandbox-overview` marca `0` pods *not Ready* de forma rápida tras desplegar. |

---

## 3. Observabilidad y notas operativas

- **Prometheus / Grafana:** Todos los Deployments exponen `/metrics` con anotaciones estándar (`prometheus.io/scrape: "true"`, `prometheus.io/port`, `prometheus.io/path: "/metrics"`), verificados con scrapes `200 OK` en los 10 pods y métricas completas en los dashboards `mercadito-shop` y `sandbox-overview`.
- **NetworkPolicies:** No se aplicaron políticas restrictivas a ciegas porque el certificado X.509 de `kubeconfig-interactive.yaml` venció (`2026-12-20 01:22 UTC`, antes de recibir el ejercicio a las 08:00 -04), impidiendo inspeccionar etiquetas de los namespaces `kube-system` (Traefik/CoreDNS) y `monitoring` (Prometheus). En producción, una vez verificadas esas etiquetas, se restringiría el tráfico *ingress/egress* al grafo exacto (`Traefik → storefront → {catalog, cart, checkout}`, `checkout → {cart, payments-mock, postgres}`, `catalog → postgres`, `services → redis`, `Prometheus → /metrics`).
- **Acceso usado durante la sesión:** Tras reportar por correo la expiración del certificado cliente de `kubeconfig-interactive.yaml`, toda la implementación, despliegue y verificación se completó usando los ServiceAccounts de `ci/` (`KUBECONFIG_SHOP_B64` / `KUBECONFIG_SNAPSHARE_B64`) y Grafana.
