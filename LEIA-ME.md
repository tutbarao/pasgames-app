# App Pas Games (Capacitor 9) com configuração remota

O app abre com uma animação da logo e depois carrega o link definido no arquivo `config.json` do seu site.
Mudou o `config.json`? Na próxima vez que o app for aberto, ele já usa o novo link, nome, logo e cores, sem atualizar o app.

## O arquivo que controla tudo: `https://drakorya.com.br/app/config.json`
```json
{
  "name": "Pas Games",
  "url": "https://pasgamestudio.com.br/",
  "logo": "https://drakorya.com.br/app/logo.png",
  "logoLeft": "https://drakorya.com.br/app/logo-left.png",
  "logoRight": "https://drakorya.com.br/app/logo-right.png",
  "background": "#0a0c0f",
  "accent": "#a6f02a",
  "loadingText": "Loading…",
  "introSeconds": 3.5,
  "notice": "",
  "showName": false
}
```
| Campo | O que faz |
|---|---|
| url | página que o app abre (precisa ser do pasgamestudio.com.br) |
| name | nome mostrado na abertura (se showName = true) e no título |
| logo | logo inteira (PNG transparente, ~1300 px de largura) |
| logoLeft / logoRight | as duas metades da logo, do MESMO tamanho da logo inteira (cada uma só com sua parte, o resto transparente). A esquerda entra pela esquerda e a direita pela direita. Deixe "" (vazio) para usar só a logo inteira com efeito de zoom |
| background / accent | cor de fundo e cor do brilho/barra de carregamento |
| loadingText | texto embaixo da barra |
| introSeconds | duração da abertura em segundos |
| notice | aviso opcional no rodapé da abertura (ex.: "New game out!") |

Se o site estiver fora do ar, o app usa a última configuração que funcionou. Se nunca funcionou, usa a padrão (escrita no topo do `www/index.html`).

Segurança: o app só abre endereços de **pasgamestudio.com.br, drakoryagames.com.br e drakorya.com.br** (e subdomínios). Para liberar outro domínio seu, edite `ALLOWED_HOSTS` em `www/index.html` e `allowNavigation` em `capacitor.config.json` e gere o app de novo.

## O que só muda gerando o app de novo
- Nome do app embaixo do ícone: `capacitor.config.json` → `appName` (e `android/app/src/main/res/values/strings.xml`)
- Ícone e splash: troque as imagens em `assets/` e rode `npm run assets`
- ID na loja: `appId` (defina antes de publicar)

## Gerar o APK no Windows
1. Instale Node.js 24 LTS e Android Studio.
2. Nesta pasta: `npm install` e depois `npx cap sync android`
3. `npx cap open android` → Build → Build APK(s). APK em `android/app/build/outputs/apk/debug/`.
Ou suba a pasta para o GitHub: `.github/workflows/android-apk.yml` gera o APK sozinho (Actions → Artifacts).

## iPhone
Precisa de Mac com Xcode: `npx cap open ios`.

## Servidor do config (drakorya.com.br)
O config.json e as logos ficam em `https://drakorya.com.br/app/`. Esse servidor precisa liberar o acesso (CORS), senão o teste no navegador não lê o config e o brilho da logo não aparece.
- Apache: o arquivo `.htaccess` já vem dentro da pasta `app/`.
- Nginx: dentro do `server { }`, adicione:
```
location /app/ {
    add_header Access-Control-Allow-Origin "*" always;
    add_header Cache-Control "no-cache" always;
}
```
e rode `sudo nginx -t && sudo systemctl reload nginx`.
Para trocar o servidor do config: `CONFIG_URL` no topo do script de `www/index.html` (exige gerar o app de novo).
