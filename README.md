# AZidéia do Mor

Aplicativo web instalável para registrar ideias de programação a dois e sugerir datas no calendário.

## Publicação no GitHub Pages

1. No GitHub, abra **Settings → Pages**.
2. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/(root)`; salve.
4. O site será publicado em `https://patriick0.github.io/azideia-do-mor/`.

## Instalação no celular

Abra o endereço HTTPS no Samsung Internet e escolha **Adicionar à tela inicial** ou **Instalar aplicativo**. O manifesto PWA utiliza um ícone SVG vetorial, que permanece nítido em diferentes tamanhos. O service worker mantém os arquivos principais em cache para uso offline depois da primeira visita.

## Arquivos principais

- `index.html`: aplicação.
- `manifest.webmanifest`: nome, cores, modo de exibição e ícone do PWA.
- `service-worker.js`: cache básico para funcionamento offline após a primeira visita.
- `icons/icon.svg`: ícone vetorial do aplicativo e favicon.