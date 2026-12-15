# Arquitetura — GUEDES 1.3.0

- Aplicação estática de página única, sem framework ou dependências externas.
- HTML, CSS e JavaScript incorporados no `index.html`.
- `public/index.html` é a cópia de publicação.
- `manus-routes.json` declara a rota `/`.
- Imagens da galeria são servidas localmente em `assets/certificados/`.
- Galeria usa elementos `button`, texto alternativo e visualizador modal com fechamento por Escape e clique externo.
- A base 1.2.0 exportada foi preservada como conteúdo e comportamento; a mudança funcional desta versão é a seção documental.
