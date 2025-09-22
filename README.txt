Runner PRO — Pacote pronto para hospedar
Arquivos incluídos:
- index.html  (jogo)
- manifest.json
- sw.js
- icon-192.png / icon-512.png

Como testar localmente:
1. Baixe e extraia o arquivo.
2. Abra index.html em um navegador moderno. Para melhor compatibilidade PWA, hospede em um servidor local (ex: `python -m http.server` a partir da pasta).

Como hospedar no GitHub Pages:
1. Crie um repositório e envie os arquivos (index.html na raiz).
2. No GitHub, ative GitHub Pages apontando para a branch main / master (Settings → Pages).
3. Aguarde e acesse o link público. O jogo ficará carregável como PWA (botão de instalar se suportado).

Exportar para mobile (opções):
- Android: hospede os arquivos em HTTPS e então abra no Chrome → "Instalar app" para gerar um PWA que funciona como app. Para gerar APK nativo, use ferramentas como PWABuilder (https://www.pwabuilder.com) ou TWA (Trusted Web Activity) com Android Studio.
- iOS: Safari permite "Adicionar à Tela de Início", porém o suporte a service workers/PWA é limitado comparado ao Android.
