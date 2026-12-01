# poc-frontend-ops

Valores de despliegue del frontend para el chart central `poc-central/charts/micro`.

## Estructura

```text
cr/uat/1/
├── params.yaml   # nombre de la Application, namespace, AppProject y cluster
└── values.yaml   # imagen, réplicas, probes, recursos, Ingress y seguridad
```

## Uso

Desde el repo `poc-central`:

```bash
helm template poc-frontend-uat1 charts/micro -n poc \
  -f ../poc-frontend-ops/cr/uat/1/values.yaml
```

El Ingress se genera solo si `ingress.enabled: true` y publica el host `poc.local`.
