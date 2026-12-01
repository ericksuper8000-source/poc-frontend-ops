# poc-frontend-ops

Valores de despliegue del frontend para el chart central `poc-central/charts/micro`. Este repo no contiene código ni imágenes: solo la configuración que ArgoCD usa para desplegar el frontend y su Ingress en el namespace `poc`.

## Estructura

```text
cr/uat/1/
|-- params.yaml   # nombre de la Application, proyecto, namespace, server y opsRepo
`-- values.yaml   # imagen, appVersion, réplicas, probes, Ingress, PDB y seguridad
```

## Cómo se comunica con los demás repos

```text
poc-frontend (código + CI)
   |
   | tag cr-uat1-* -> build + nginx -t + Trivy + push a ghcr.io
   `-- actualiza image + appVersion en este repo
                              |
                              v
ArgoCD ApplicationSet (poc-central/appsets/appset.yaml)
   |-- generador git lee cr/uat/1/params.yaml de este repo
   |-- crea la Application poc-frontend-uat1
   |-- source 1: chart de poc-central
   `-- source 2 ($ops): values.yaml de este repo
                              |
                              v
Deployment/Service/Ingress poc-frontend en namespace poc
   |
   |-- Ingress poc.local -> frontend nginx
   `-- nginx /api/ -> poc-backend.poc.svc.cluster.local:80 -> backend:8080 -> postgres:5432
```

- El `ApplicationSet` lee `params.yaml`; por eso este repo debe mantener `name`, `project`, `server`, `namespace` y `opsRepo`.
- ArgoCD combina el chart de `poc-central` con `values.yaml` de este repo; el chart no guarda valores de frontend.
- El CI de `poc-frontend` actualiza **solo** `image` (por digest) y `appVersion`; no cambia réplicas, Ingress ni configuración manual.
- El frontend no habla directo con PostgreSQL: solo llama al backend por el Service `poc-backend`.
- El Ingress se genera solo si `ingress.enabled: true`; el host es `poc.local`.

## Values principales

| Clave | Uso |
| --- | --- |
| `image` | Imagen por digest `@sha256:...` |
| `appVersion` | Versión legible de la release |
| `replicaCount` | 2 réplicas |
| `service.port` | 80 |
| `probes` | `/health` |
| `pdb` | `minAvailable: 1` |
| `securityContext` | UID/GID 101 de `nginx-unprivileged` |
| `ingress` | `enabled: true`, host `poc.local`, path `/` |
| `externalSecrets` | `false`; el frontend no necesita el Secret de PostgreSQL |

## Release 3

Al cierre de la PoC:

- Commit `0cf2332` (`deploy cr-uat1-3 uat1-3-5f6411ae`).
- `appVersion: uat1-3-5f6411ae`.
- Imagen `ghcr.io/ericksuper8000-source/poc-frontend@sha256:c89a47d...`.

## Uso local

Desde `poc-central`:

```bash
helm template poc-frontend-uat1 charts/micro -n poc \
  -f ../poc-frontend-ops/cr/uat/1/values.yaml
```

`yq` normaliza las líneas en blanco del `values.yaml`; el commit automático cambia `image`, `appVersion` y el espaciado, no la configuración funcional.

## Seguridad

- No hay secretos en este repo; el frontend no usa `poc-db`.
- La deploy key `OPS_DEPLOY_KEY` del CI solo puede escribir en este repositorio.
- El frontend corre con Pod Security `restricted`, UID 101 y `seccompProfile: RuntimeDefault`.
- El Ingress es la única entrada pública; el Service es `ClusterIP`.

## Repos relacionados

- [`poc-central`](https://github.com/ericksuper8000-source/poc-central): chart y ApplicationSet.
- [`poc-backend`](https://github.com/ericksuper8000-source/poc-backend): API.
- [`poc-frontend`](https://github.com/ericksuper8000-source/poc-frontend): código y CI.
- [`poc-backend-ops`](https://github.com/ericksuper8000-source/poc-backend-ops): values del backend.
