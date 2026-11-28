# LagFix

1. Abra esta pasta no Android Studio (ele gera o Gradle wrapper e baixa as dependências) e rode no celular.
2. "Medir ping": informe o IP/porta TCP do servidor do jogo (ou algum host próximo) e compare Wi-Fi x dados x túnel.
3. Túnel (opcional): cole uma config WireGuard do seu servidor. Para rotear só o jogo, adicione na seção [Interface]:

   IncludedApplications = com.activision.callofduty.shooter

## Servidor grátis (Oracle Cloud Always Free ou GCP e2-micro)
- Instale WireGuard (ex.: script `angristan/wireguard-install`), crie um cliente e cole o .conf no app.
- Escolha a região mais perto do servidor do jogo.

## Limites desta versão
- Escolhe o melhor caminho por medição, mas não envia pacotes duplicados pelas duas redes ao mesmo tempo (multipath real exige um relay próprio).

## Gerar o APK sem PC (GitHub)
1. Crie um repositório e envie todos os arquivos desta pasta (incluindo a pasta .github).
2. Aba Actions > "Build APK" > aguarde terminar.
3. Baixe o artefato "LagFix-apk", extraia e instale no celular (permitir fontes desconhecidas).
