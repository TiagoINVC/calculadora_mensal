# Gastos a dois — app para PC e telemóvel

Esta pasta é a app completa. O site fica no GitHub (só o código) e os dados ficam num ficheiro do OneDrive, partilhado entre vocês os dois.

## 1. Publicar no GitHub (≈10 min)
1. Cria conta em github.com e um repositório novo chamado `gastos` (público).
2. "Add file" → "Upload files" e arrasta para lá todos os ficheiros desta pasta (menos este README, se quiseres). "Commit changes".
3. "Settings" → "Pages" → Branch `main`, pasta `/ (root)` → Save.
4. Ao fim de 1–2 minutos o site fica em `https://O-TEU-UTILIZADOR.github.io/gastos/`.

## 2. Registar a app na Microsoft (≈10 min)
1. Vai a portal.azure.com e entra com a tua conta Microsoft pessoal. (Não precisas de subscrição paga.)
2. "Microsoft Entra ID" → "App registrations" → "New registration".
3. Nome: `Gastos a dois`. Tipo de conta: **"Accounts in any organizational directory and personal Microsoft accounts"**.
4. Redirect URI: plataforma **"Single-page application (SPA)"**, valor `https://O-TEU-UTILIZADOR.github.io/gastos/` (com a barra final, exatamente assim). "Register".
5. Em "API permissions" → "Add a permission" → Microsoft Graph → Delegated → `Files.ReadWrite.All`.
6. Copia o **Application (client) ID** da página principal da app.

## 3. Ligar as duas partes
1. No GitHub abre `config.js`, clica no lápis e substitui `COLE-AQUI-O-CLIENT-ID` pelo ID copiado. "Commit changes".

## 4. Primeira utilização
1. Abre o site, "Entrar com Microsoft" e aceita as permissões.
2. Escolhe **"Criar ficheiro no meu OneDrive"**. Cria `Gastos-a-dois/gastos.json`.
3. No OneDrive (onedrive.live.com) partilha esse ficheiro com a outra pessoa, **com permissão de editar**, e envia-lhe o link.
4. A outra pessoa abre o site, entra com a sua conta Microsoft, escolhe **"Ligar ao ficheiro partilhado"** e cola o link. Só é preciso uma vez por dispositivo.

## 5. Instalar como app
- **PC (Chrome ou Edge):** ícone de instalar na barra de endereço.
- **Android (Chrome):** menu ⋮ → "Instalar app".
- **iPhone (Safari):** Partilhar → "Adicionar ao ecrã principal".

## Notas
- O site no GitHub só tem código. Os dados financeiros ficam apenas no teu OneDrive.
- Se os dois guardarem ao mesmo tempo, a app tenta outra vez sozinha, por isso nada se perde. A página atualiza a cada 30 segundos.
- Sem internet mostra os últimos dados, mas não deixa guardar.
- Prefere contas Microsoft pessoais. Contas de trabalho ou escola podem bloquear a partilha ou o consentimento da app.
- Os dados da versão de teste dentro do Claude não passam para aqui.
