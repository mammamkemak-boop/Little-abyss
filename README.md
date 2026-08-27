# Little Abyss — PWA para GitHub Pages

Esta pasta é uma versão instalável do Little Abyss.

## O que já está configurado

- `index.html` — jogo.
- `manifest.webmanifest` — identidade do app.
- `sw.js` — cache/offline.
- `icons/` — ícones 192/512 + SVG.
- `.nojekyll` — evita processamento desnecessário do Jekyll.
- `.github/workflows/pages.yml` — deploy automático para GitHub Pages.
- `404.html` — fallback simples.

GitHub Pages publica arquivos estáticos de um repositório e os sites `github.io` são servidos por HTTPS, o que é importante para recursos PWA como service workers.

## Publicar

1. Crie um repositório público no GitHub, por exemplo `little-abyss`.
2. Envie TODO o conteúdo desta pasta para a raiz do repositório.
3. Faça commit/push na branch `main`.
4. No GitHub, abra **Settings → Pages**.
5. Em **Build and deployment**, selecione **GitHub Actions**.
6. Aguarde o workflow terminar.
7. Abra o endereço mostrado pelo GitHub Pages.
8. No Android/Chrome, use **Adicionar à tela inicial / Instalar app**.

## Importante para project sites

O PWA usa caminhos relativos (`./`) de propósito. Isso permite que funcione em um endereço como:

`https://SEU-USUARIO.github.io/little-abyss/`

sem precisar editar o código para o nome do repositório.

## Atualizações

Depois que o site estiver instalado, novas versões do `index.html` podem ser distribuídas pelo service worker. O cache usa uma versão (`little-abyss-v2-pwa`) que pode ser incrementada em `sw.js` quando houver uma atualização importante.

## Limitações

O save atual usa `localStorage`, portanto o progresso fica no navegador/dispositivo. Ele não é uma conta online/cloud save.
