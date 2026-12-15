# Finlume: do site à Play Store

## 1. Publicar o site (obrigatório, precisa de HTTPS)
Envie esta pasta inteira para uma hospedagem com HTTPS (Netlify, Vercel, Cloudflare Pages, Firebase Hosting ou GitHub Pages).
A pasta `.well-known` precisa ir junto (alguns hosts ignoram pastas com ponto; no Netlify/Vercel funciona normalmente).
Teste no Chrome do Android: deve aparecer "Instalar app". No iPhone: Safari > Compartilhar > Adicionar à Tela de Início.

## 2. Gerar o app Android (TWA, o app abre o seu site em tela cheia pelo Chrome)
Caminho mais fácil: https://www.pwabuilder.com
1. Cole o endereço do seu site e clique em Package for stores > Android.
2. Defina o Package ID (ex.: br.com.seunome.finlume), nome Finlume e deixe "Signing key: create new".
3. Baixe o pacote: ele traz o arquivo .aab e a chave de assinatura. Guarde a chave (sem ela você não atualiza o app).

Alternativa por linha de comando: `npm i -g @bubblewrap/cli`, depois `bubblewrap init --manifest=https://SEUSITE/manifest.webmanifest` e `bubblewrap build`.

## 3. Publicar na Play Store
1. Crie a conta em https://play.google.com/console (taxa única de US$ 25).
2. Crie o app, envie o .aab em Teste fechado ou Produção.
3. Ative a Assinatura de apps do Play. Copie o SHA-256 em Integridade do app > Assinatura de apps.
4. Cole esse SHA-256 e o Package ID em `.well-known/assetlinks.json`, e publique o site de novo.
   Sem isso o app mostra uma barra de endereço do Chrome em cima.
5. Preencha a ficha: ícone 512x512 (icons/icon-512.png), imagem de recursos 1024x500, no mínimo 2 capturas de tela do celular, descrição, categoria Finanças.
6. Política de privacidade (link público), formulário de Segurança dos dados e a declaração de recursos financeiros.
   Os dados ficam só no aparelho; diga isso na política.
7. Contas pessoais novas costumam precisar de teste fechado com testadores por alguns dias antes de liberar a produção. Confira a regra atual no Play Console.

## 4. iPhone / iPad
- Sem custo: o usuário instala pelo Safari (Adicionar à Tela de Início). Funciona como app, offline.
- App Store: precisa de Mac com Xcode, conta Apple Developer (US$ 99/ano) e um empacotador como o Capacitor. A Apple costuma recusar apps que são só um site; seria preciso algo nativo a mais.

## 5. Atualizações
Altere `VERSION` em `sw.js` (ex.: finlume-v2) a cada nova versão do index.html. Usuários do app Android recebem a mudança sozinhos, sem nova publicação na Play Store.

## Importante
- Os dados (lançamentos, notas) ficam no armazenamento do aparelho. Limpar dados do Chrome ou desinstalar apaga tudo; vale criar um backup/exportação no futuro.
- Login e cadastro funcionam só no aparelho (sem servidor).
