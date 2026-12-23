<p align="center">
  <img src="../../images/hindsight-logo.png" alt="Backglance" width="140">
</p>

<h1 align="center">Tienda de plugins y temas de Backglance</h1>

<p align="center">
  Explora plugins y temas, crea tu propio plugin y envíalo a la tienda.
</p>

<p align="center">
  <a href="../zh/README.md">简体中文</a> · <a href="../zh-TW/README.md">繁體中文</a> · <a href="../../../README.md">English</a> · <a href="../ja/README.md">日本語</a> · <a href="../pt/README.md">Português</a> · <a href="README.md">Español</a>
</p>

<p align="center">
  <a href="https://github.com/Tomotsugu-dev/Backglance/releases"><img alt="Última versión de Backglance" src="https://img.shields.io/github/v/release/Tomotsugu-dev/Backglance?color=blue&amp;logo=github"></a>
  <a href="../../../LICENSE"><img alt="Licencia MIT" src="https://img.shields.io/badge/license-MIT-green"></a>
</p>

<p align="center">
  <a href="#plugins">Ver plugins</a> · <a href="#crear-un-plugin">Crear un plugin</a> · <a href="#publicar-un-plugin">Publicar un plugin</a> · <a href="#temas">Temas</a>
</p>

---

La lista de plugins de la tienda de plugins de [Backglance](https://github.com/Tomotsugu-dev/Backglance). Cada vez que el usuario abre Ajustes → Plugins, Backglance lee [plugins.json](../../../plugins.json) y los iconos de [icons/](../../../icons/) desde la rama `main` de este repositorio.

Este repositorio también guarda [themes.json](../../../themes.json), la lista de temas del [sitio de temas](https://hindsight.kyosweb.com/themes/).

## Plugins

| Icono | Plugin | Qué hace | Código |
|---|---|---|---|
| <img src="../../../icons/hindsight-focus.png" alt="" width="28"> | Focus | Cronometra tu trabajo a tu ritmo, te avisa cuando te distraes y funciona con la isla | [Tomotsugu-dev/backglance-focus](https://github.com/Tomotsugu-dev/backglance-focus) |
| <img src="../../../icons/hindsight-garden.png" alt="" width="28"> | Time Garden (时光花园) | Convierte el tiempo que pasas leyendo o programando en flores para un jardín | [Yoshino2000/hindsight-garden](https://github.com/Yoshino2000/hindsight-garden) |

Los dos son plugins oficiales. El repositorio de Time Garden es de Yoshino2000, y Tomotsugu-dev es coautor.

## Crear un plugin

La documentación para desarrolladores está disponible en [inglés](../../en/getting-started.md) y [chino simplificado](../../zh/getting-started.md):

- [Primeros pasos](../../en/getting-started.md): crea un plugin pequeño e instálalo desde un zip
- [Referencia de la API](../../en/api.md): campos del manifest, métodos, eventos y límites
- [Permisos](../../en/permissions.md): qué permite cada permiso, con cuál debe pedirse y qué ve el usuario al instalar
- [La isla](../../en/island.md): qué puede mostrar un plugin en la isla de la barra de menús de macOS, con una página por componente

Los plugins necesitan Backglance 0.10.0 o posterior.

## Publicar un plugin

Los plugins y sus nuevas versiones se publican mediante pull request. Los pasos, los campos de `plugins.json` y lo que se revisa están en [CONTRIBUTING.md](../../../CONTRIBUTING.md) (en inglés).

## Temas

Un tema cambia el aspecto de Backglance. En el [sitio de temas](https://hindsight.kyosweb.com/themes/) puedes probar cada tema en el navegador antes de descargarlo. Descomprime la descarga y, en Backglance, abre Ajustes → Apariencia → Temas personalizados, haz clic en Importar tema y elige `theme.json`.

- Cómo crear un tema: [Write a Backglance theme](../../en/themes.md) (en inglés)
- Cómo publicar un tema: [Themes](../../../CONTRIBUTING.md#themes) en CONTRIBUTING.md (en inglés)

Los temas necesitan Backglance 0.10.2 o posterior.

## Plugins de terceros

Cualquiera puede enviar un plugin mediante pull request. Cada plugin se revisa antes de publicarse. Salvo Time Garden, un plugin cuyo repositorio no está bajo `Tomotsugu-dev` es un plugin de terceros: antes de instalarlo, se avisa al usuario de que no es oficial y de que podría filtrar información personal. Backglance solo comprueba en qué cuenta está el repositorio, así que por ahora este aviso también aparece con Time Garden.

<h2 align="center">Licencia</h2>

<p align="center">
  La lista de plugins de este repositorio se publica bajo la <a href="../../../LICENSE">Licencia MIT</a>.<br/>
  Cada plugin se distribuye bajo la licencia de su propio repositorio.
</p>
