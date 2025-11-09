Galactic Snack 2.0 - Futurista (ZIP contents)
============================================

Arquivos incluídos:
- index.html  -> jogo completo (HTML + JS + CSS)
- firebase-config.js (opcional - não incluído por segurança)

Recursos implementados:
- Fases (níveis, chuva de meteoros, boss)
- Efeitos sonoros básicos e música (substituível)
- Leaderboard privado (localStorage) e público (Firebase Realtime Database - opcional)
- Plano de publicação: subir os arquivos no GitHub (index.html e firebase-config.js se usar leaderboard público)

Como ativar leaderboard público (Firebase):
1) Vá ao https://console.firebase.google.com/ e crie um novo projeto.
2) Ative Realtime Database (Database -> Realtime Database) e, temporariamente para testes, defina regras para leitura/escrita:
   {
  "rules": {
    "scores": {
      ".read": true,
      ".write": true
    }
  }
}
3) Em Project settings -> SDK setup, copie o snippet de configuração (objeto com apiKey, projectId, databaseURL, etc).
4) Crie um arquivo chamado 'firebase-config.js' na mesma pasta do index.html com o conteúdo:
   window.FIREBASE_CONFIG = { <cole aqui o objeto de configuração> };
5) Faça upload de index.html (e firebase-config.js) para o GitHub repository e ative GitHub Pages (branch main, root).
6) Abra a página pública e o leaderboard público ficará visível (pode demorar alguns segundos).

Observações:
- Modo privado (local) salva as pontuações apenas no navegador (localStorage). Útil se quiser manter seu ranking privado.
- Se quiser que eu monte o firebase-config.js por você, me diga e eu te explico passo a passo como obter o objeto do Firebase Console e eu insiro aqui no arquivo pronto.
- Posso também adicionar músicas e sons mais ricos (se você quiser, me diz o estilo da trilha).

Pronto para eu gerar o ZIP com tudo empacotado agora?

