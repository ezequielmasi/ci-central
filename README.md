# CI centralizado

Este repositorio ofrece un workflow reusable de GitHub Actions (`.github/workflows/docker-ci.yml`) y una composite action (`setup-ambiente/action.yml`) para que los repositorios consumidores compartan la preparación, las pruebas y el flujo de imagen de contenedor.

## Composite action `setup-ambiente`

La acción realiza checkout del repositorio, configura Node.js con la versión indicada por `node-version` (20 por defecto) y cachea `~/.npm` con una clave basada en el sistema operativo y los `package-lock.json`. La caché usa una clave de recuperación por sistema operativo.

## Workflow reusable

El workflow se invoca mediante `workflow_call` y requiere el input `image-name`, nombre de imagen sin registro ni usuario. Acepta además `node-version` para el paso de build (predeterminado `20`), y las matrices JSON `node-versions` (predeterminada `18`, `20`, `22`) y `runners` (predeterminados `ubuntu-22.04`, `ubuntu-24.04`).

La secuencia configurada es:

1. Ejecutar `npm ci` y `npm test --if-present` para cada combinación de runner y versión de Node. El workflow consumidor debe definir sus tests en ese script para que se ejecuten en la matriz.
2. Después de que pase la matriz, construir la imagen localmente con Buildx (`load: true`, `push: false`).
3. Escanear la imagen con Trivy para severidad `CRITICAL`, con `exit-code: '1'` y sin ignorar vulnerabilidades sin solución. Un hallazgo bloqueante hace fallar el job antes de publicar.
4. En eventos distintos de `pull_request`, autenticar con `GITHUB_TOKEN` y publicar en GHCR. Los metadatos generan un tag con el SHA completo y `latest` solo en la rama predeterminada.

El workflow declara `contents: read` para pruebas y para el job de build, y `packages: write` en el job que publica en GHCR. El caller también otorga `packages: write` al job reusable.

## Consumo desde un repositorio

El workflow caller debe apuntar al workflow reusable y entregar un nombre de imagen, por ejemplo:

```yaml
jobs:
  ci:
    permissions:
      contents: read
      packages: write
    uses: OWNER/ci-central/.github/workflows/docker-ci.yml@main
    with:
      image-name: api-demo
    secrets: inherit
```

El valor `OWNER` debe ser el owner literal confirmado para ambos repositorios. En este repositorio hay dos referencias `TU_USUARIO` a la composite action en `docker-ci.yml`; el caller de `api-demo` contiene la tercera referencia pendiente. No se debe inferir el owner desde el repositorio de ejemplo. GitHub requiere referencias `uses` estáticas, por lo que estas referencias deben corregirse antes de que Actions pueda resolverlas.

## Estado de verificación y pendientes

Verificado localmente: el archivo del workflow reusable y la composite action se pueden parsear como YAML con PyYAML; esto solo comprueba la sintaxis YAML, no la validez semántica de GitHub Actions ni una ejecución alojada. Las pruebas de la API se ejecutan localmente con `npm ci && npm test`; el workflow las repetirá por su matriz cuando los repositorios estén configurados.

Pendiente de configuración autorizada: confirmar el owner, configurar y publicar los remotos/repositorios en GitHub, observar una ejecución de Actions y la evidencia de Gatekeeper, y configurar `Required reviewers` si se requiere esa protección. No se ha realizado push ni publicación desde este trabajo. GHCR y la protección del entorno solo pueden verificarse con la configuración y permisos de GitHub correspondientes.
# ci-central
# ci-central
# ci-central
