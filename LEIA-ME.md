# Mochileiro Azul v2 - ranqueada online

## 1) Criar o servidor (Firebase, grátis) - só uma vez
1. Entre em console.firebase.google.com, crie um projeto (pode desligar o Google Analytics).
2. Menu "Build" > "Realtime Database" > "Criar banco de dados" > escolha qualquer região > "Iniciar no modo de teste".
3. Aba "Regras": apague tudo, cole o texto abaixo e clique em "Publicar":
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
4. Na aba "Dados", copie a URL do banco (começa com https:// e termina com firebaseio.com ou firebasedatabase.app).
5. Abra o arquivo config.js no GitHub (lápis de editar) e cole a URL entre as aspas de window.FB_URL. Commit.

## 2) Gerar o APK
Mesmo processo de antes: suba index.html, config.js, package.json, capacitor.config.json no repositório e atualize o arquivo .github/workflows/build-apk.yml com o novo build-apk.yml. A aba Actions gera o APK.

## Avisos
- As regras acima deixam o banco aberto (qualquer pessoa com a URL pode ler e escrever). Serve para um jogo entre amigos, mas não impede trapaças.
- Sem a URL no config.js, os modos online mostram "Servidor não configurado".
