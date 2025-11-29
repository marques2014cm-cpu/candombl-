# Candomblé — Site

Projeto: site estático com conteúdo introdutório sobre Candomblé (itans, cantigas, toques e história).

Resumo

- Site estático em HTML/CSS com várias páginas: `index.html`, `itans.html`, `historia.html`, `sobre-nos.html`, entre outras.

Estrutura principal

- `index.html` — página inicial
- `introducao.html`, `nossa-historia.html`, `historia.html` — páginas de texto
- `itans.html`, `itans-exu.html`, `Itan Osun.html`, `itans-oxaguian.html` — páginas de itans
- `cantigas.html`, `ixexe.html`, `toque-ogum.html`, `toque-oya.html`, `toque-oxaguian.html` — cantigas e toques
- `README.md`, `.gitignore` — arquivos de projeto

Executar localmente

- Abra `index.html` no navegador (duplo-clique no arquivo ou `Ctrl+O` no navegador e selecione o arquivo).

Usando Git (comandos básicos)

1. Inicializar (apenas se ainda não existir):
   ```powershell
   git init
   ```
2. Adicionar arquivos e criar commit:
   ```powershell
   git add .
   git commit -m "Initial commit"
   ```
3. Adicionar remote e enviar para o GitHub (exemplo já configurado neste projeto):
   ```powershell
   git remote add origin https://github.com/marques2014cm-cpu/candombl-.git
   git branch -M main
   git push -u origin main
   ```

Publicação (GitHub Pages)

- Este repositório contém um workflow do GitHub Actions (`.github/workflows/pages.yml`) que publica automaticamente o conteúdo da branch `main` no GitHub Pages após um push.
- URL provável: `https://marques2014cm-cpu.github.io/candombl-` (confirme no painel do repositório).

Imagens

- Coloque os arquivos de imagem (ex.: `Osun.jpg`, `exu5.jpg`, `oxaguian5.jpg`) na mesma pasta do site — já existem várias imagens no repositório.

Contribuindo

- Faça alterações em uma branch e abra um Pull Request.
- Respeite direitos autorais ao adicionar imagens externas.

Contato

- Se quiser que eu ajuste a publicação (ex.: `CNAME`, custom domain) ou melhore o README, diga o que prefere.

Licença

- Adicione uma licença se desejar (ex.: `MIT`).
