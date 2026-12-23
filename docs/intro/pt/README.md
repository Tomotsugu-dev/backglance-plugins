<p align="center">
  <img src="../../images/hindsight-logo.png" alt="Backglance" width="140">
</p>

<h1 align="center">Loja de plugins e temas do Backglance</h1>

<p align="center">
  Explore plugins e temas, crie o seu plugin e envie-o para a loja.
</p>

<p align="center">
  <a href="../zh/README.md">简体中文</a> · <a href="../zh-TW/README.md">繁體中文</a> · <a href="../../../README.md">English</a> · <a href="../ja/README.md">日本語</a> · <a href="README.md">Português</a> · <a href="../es/README.md">Español</a>
</p>

<p align="center">
  <a href="https://github.com/Tomotsugu-dev/Backglance/releases"><img alt="Versão mais recente do Backglance" src="https://img.shields.io/github/v/release/Tomotsugu-dev/Backglance?color=blue&amp;logo=github"></a>
  <a href="../../../LICENSE"><img alt="Licença MIT" src="https://img.shields.io/badge/license-MIT-green"></a>
</p>

<p align="center">
  <a href="#plugins">Ver plugins</a> · <a href="#criar-um-plugin">Criar um plugin</a> · <a href="#publicar-um-plugin">Publicar um plugin</a> · <a href="#temas">Temas</a>
</p>

---

A lista de plugins da loja de plugins do [Backglance](https://github.com/Tomotsugu-dev/Backglance). Sempre que o usuário abre Ajustes → Plugins, o Backglance lê o [plugins.json](../../../plugins.json) e os ícones em [icons/](../../../icons/) da branch `main` deste repositório.

Este repositório também guarda o [themes.json](../../../themes.json), a lista de temas do [site de temas](https://hindsight.kyosweb.com/themes/).

## Plugins

| Ícone | Plugin | O que faz | Código |
|---|---|---|---|
| <img src="../../../icons/hindsight-focus.png" alt="" width="28"> | Focus | Cronometra seu trabalho no seu ritmo, avisa quando você se distrai e funciona com a ilha | [Tomotsugu-dev/backglance-focus](https://github.com/Tomotsugu-dev/backglance-focus) |
| <img src="../../../icons/hindsight-garden.png" alt="" width="28"> | Time Garden (时光花园) | Transforma o tempo que você passa lendo ou programando em flores para um jardim | [Yoshino2000/hindsight-garden](https://github.com/Yoshino2000/hindsight-garden) |

Os dois são plugins oficiais. O repositório do Time Garden é de Yoshino2000, e Tomotsugu-dev é coautor.

## Criar um plugin

A documentação para desenvolvedores está disponível em [inglês](../../en/getting-started.md) e [chinês simplificado](../../zh/getting-started.md):

- [Primeiros passos](../../en/getting-started.md): crie um plugin pequeno e instale-o a partir de um zip
- [Referência da API](../../en/api.md): campos do manifest, métodos, eventos e limites
- [Permissões](../../en/permissions.md): o que cada permissão permite, com qual outra ela deve ser pedida e o que o usuário vê na instalação
- [A ilha](../../en/island.md): o que um plugin pode mostrar na ilha da barra de menus do macOS, com uma página para cada componente

Os plugins exigem o Backglance 0.10.0 ou posterior.

## Publicar um plugin

Plugins e novas versões entram na loja por pull request. Os passos, os campos do `plugins.json` e o que a revisão verifica estão em [CONTRIBUTING.md](../../../CONTRIBUTING.md) (em inglês).

## Temas

Um tema muda a aparência do Backglance. No [site de temas](https://hindsight.kyosweb.com/themes/), você pode testar cada tema no navegador antes de baixá-lo. Descompacte o download e, no Backglance, abra Ajustes → Aparência → Temas personalizados, clique em Importar tema e escolha `theme.json`.

- Como criar um tema: [Write a Backglance theme](../../en/themes.md) (em inglês)
- Como publicar um tema: [Themes](../../../CONTRIBUTING.md#themes) no CONTRIBUTING.md (em inglês)

Os temas exigem o Backglance 0.10.2 ou posterior.

## Plugins de terceiros

Qualquer pessoa pode enviar um plugin por pull request. Todo plugin é revisado antes de entrar na lista. Com exceção do Time Garden, um plugin cujo repositório não está em `Tomotsugu-dev` é um plugin de terceiros: antes de instalá-lo, o usuário é avisado de que ele não é oficial e pode vazar informações pessoais. O Backglance só verifica em qual conta o repositório está, então, por enquanto, esse aviso também aparece para o Time Garden.

<h2 align="center">Licença</h2>

<p align="center">
  A lista de plugins deste repositório é publicada sob a <a href="../../../LICENSE">Licença MIT</a>.<br/>
  Cada plugin é distribuído sob a licença do seu próprio repositório.
</p>
