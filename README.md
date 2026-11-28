# Meu Diário de Glicemia — APK Android

Projeto web empacotado com Capacitor 8 e compilado pelo GitHub Actions.

## Estrutura
- `www/`: aplicativo web, manifesto, service worker e ícones.
- `capacitor.config.json`: identificação Android e pasta web.
- `.github/workflows/android.yml`: compila um APK de teste automaticamente.

## Gerar APK pelo GitHub usando o celular
1. Crie um repositório novo no GitHub, por exemplo `meu-diario-glicemia`.
2. Envie todos os arquivos e pastas deste projeto para a raiz do repositório. Ative a opção para enviar também arquivos ocultos, especialmente `.github/workflows/android.yml`.
3. Confirme que a branch principal se chama `main`.
4. Abra a aba **Actions** do repositório. Na primeira utilização, confirme **I understand my workflows, go ahead and enable them**, se aparecer.
5. O fluxo **Gerar APK Android** será iniciado após o envio para `main`. Também pode abrir o fluxo e tocar em **Run workflow**.
6. Aguarde ficar verde. Abra a execução concluída, localize **Artifacts** e baixe `Meu-Diario-Glicemia-APK`.
7. Extraia o ZIP baixado e instale `app-debug.apk` no Android. Se solicitado, permita instalação de aplicativos dessa fonte.

## Importante sobre seus dados
- O APK usa armazenamento local próprio do aplicativo. Os dados que estavam no PWA/navegador não são copiados automaticamente para o APK.
- Antes de migrar, exporte o backup JSON no aplicativo antigo. Depois de instalar o APK, use **Importar backup**.
- Mantenha o backup guardado em local seguro. Desinstalar o APK ou limpar os dados do aplicativo pode apagar os registros locais.
- Este APK `debug` serve para instalar e testar. Para publicar na Play Store ou distribuir atualizações assinadas, será necessário configurar uma chave de assinatura de release e proteger essa chave nos GitHub Secrets.
- O relatório PDF abre uma página de impressão. No Android, escolha **Salvar como PDF** no menu de impressão/compartilhamento.
- As cores são referências visuais: abaixo de 75 e acima de 150 mg/dL em vermelho; de 75 a 150 mg/dL em verde.

## Identificação do aplicativo
- Nome: Meu Diário de Glicemia
- Application ID: `com.diarioglicemia.app`

## Observação técnica
O workflow gera o projeto Android durante a execução e publica o APK como Artifact por 30 dias. Não é necessário instalar Android Studio nem compilar localmente.
