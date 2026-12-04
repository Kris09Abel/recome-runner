# RecoMe runner

Repositorio publico solo con el workflow. El codigo real se clona en caliente desde
`Kris09Abel/recome-worker` (privado) usando el secret `CODE_REPO_TOKEN`. Las credenciales
viven en GitHub Secrets, nunca en el repo.

## Como funciona

- `schedule` cada 6 h como red de seguridad y auto-encadenado al inicio de cada run
  (`workflow_dispatch` con `DISPATCH_TOKEN`).
- El grupo `concurrency` impide dos ejecuciones a la vez: el siguiente run queda en
  cola y arranca al terminar el actual.
- Presupuesto interno del pipeline: 330 min (< 6 h del runner).
- `work/state` y `work/cache` se conservan con `actions/cache`.
- Runner estandar gratis para repos publicos.
- Al cerrar cada tanda se sube `report.json` como artefacto `recome-report` para el
  Monitor de la app (la API de GitHub no entrega el log en vivo: durante el run el
  Monitor muestra el estado y los pasos; al terminar, el log y el reporte).

## Parar

Crea la variable de repositorio `RECOME_CHAIN=off` y deshabilita el workflow
(`gh workflow disable recome`).