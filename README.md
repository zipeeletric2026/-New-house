# Casa Nova (APK)

Este projeto transforma o app da casa nova (`www/index.html`) em um APK de Android.
O GitHub compila tudo sozinho. Você não precisa instalar nada no computador.

## Como gerar o APK

1. Crie uma conta em github.com (se ainda não tiver).
2. Clique em **New repository**, dê um nome (por exemplo `casa-nova`) e crie. Pode ser privado.
3. Envie os arquivos deste projeto para o repositório. Escolha um dos jeitos:

   **Jeito A (pelo site)**
   - No repositório, clique em **Add file > Upload files**.
   - Arraste o conteúdo da pasta (as pastas `www` e `.github`, mais `package.json`, `capacitor.config.json` e `.gitignore`).
   - Se a pasta `.github` não aparecer ao arrastar, crie o arquivo à mão: **Add file > Create new file**, digite o nome `.github/workflows/build-apk.yml`, cole o conteúdo do arquivo de mesmo nome deste projeto e salve.
   - Clique em **Commit changes**.

   **Jeito B (pelo terminal, se você usa git)**
   ```
   git init
   git add .
   git commit -m "App casa nova"
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/casa-nova.git
   git push -u origin main
   ```

4. Abra a aba **Actions** do repositório. O trabalho "Gerar APK" começa sozinho depois do envio.
   Se não começar, clique em **Gerar APK** e depois em **Run workflow**.
5. Espere uns 5 a 10 minutos até aparecer um visto verde.
6. Clique na execução concluída. No fim da página, em **Artifacts**, baixe **casa-nova-apk**.
7. Descompacte o zip. Dentro está o `app-debug.apk`.

## Como instalar no celular

1. Passe o `app-debug.apk` para o celular (WhatsApp, e-mail, cabo ou Google Drive).
2. Abra o arquivo. O Android vai pedir para permitir instalar apps de fontes desconhecidas. Aceite só para esse arquivo.
3. Instale e abra o app **Casa Nova**.

## Como atualizar o app depois

Troque o arquivo `www/index.html` pelo novo e envie ao GitHub de novo. O APK é gerado outra vez.

## O que esta versão faz e não faz

- Funciona sem internet e salva o progresso dentro do app, no celular onde ele está instalado.
- Cada celular tem os próprios dados. Ele **não sincroniza** entre você e sua namorada. Para os dois verem o mesmo progresso, o app precisa de um banco de dados online (por exemplo Firebase). Dá para adicionar depois.
- O botão "Baixar backup" pode não funcionar dentro do APK. O salvamento automático funciona normalmente.
- É um APK de teste (debug), bom para uso pessoal. Não serve para publicar na Play Store.
