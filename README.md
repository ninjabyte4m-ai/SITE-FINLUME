# Finlume

App de finanças pessoais (entradas, saídas, categorias, notas e calendário) em um único `index.html`, sem dependências. Funciona no navegador e pode ser instalado como app (PWA) no Android e no iPhone.

## Recursos
- Capa, cadastro e login (conta guardada só no aparelho)
- Lançamentos com categorias, ícones, busca, calendário e avisos de limite
- Gráficos de gastos, extrato em PNG/PDF, comando de voz
- Tema claro/escuro automático, layout adaptado a celulares, tablets e computador
- Funciona offline (service worker)

## Estrutura
- `index.html`: o app inteiro
- `manifest.webmanifest`, `sw.js`, `icons/`: instalação e modo offline
- `.well-known/assetlinks.json`: modelo para ligar o site ao app da Play Store
- `.nojekyll`: faz o GitHub Pages servir a pasta `.well-known`
- `LEIAME.md`: guia de publicação (site e Play Store)

## Rodar localmente
```
python -m http.server 8000
```
Abra http://localhost:8000

## Publicar no GitHub Pages
1. Settings > Pages > Source: Deploy from a branch, branch `main`, pasta `/ (root)`.
2. O endereço fica `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

## Atualizar
Depois de mudar o `index.html`, aumente `VERSION` em `sw.js` (ex.: `finlume-v4`) para os aparelhos receberem a versão nova.

## Aviso
O login é local e simples, não substitui um sistema com servidor. Os dados ficam no aparelho (sem sincronização entre dispositivos).
