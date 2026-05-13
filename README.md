# IMC App

Aplicativo mobile criado com React Native + Expo para calcular o IMC (Indice de Massa Corporal) a partir de peso e altura informados pelo usuario.

## Sobre o projeto

Este app foi desenvolvido como pratica de React Native.

Funcionalidades atuais:

- Entrada de peso e altura
- Conversao automatica de virgula para ponto no calculo
- Calculo do IMC pela formula padrao
- Exibicao do valor do IMC com 2 casas decimais
- Diagnostico por faixa (magreza, normal, sobrepeso e obesidade)

Formula utilizada:

IMC = peso / (altura x altura)

## Tecnologias

- Expo 54
- React 19
- React Native 0.81

## Requisitos

- Node.js 18+
- npm (ou yarn/pnpm)
- Expo Go no celular (opcional, para testar no dispositivo)

## Como executar

1. Instale as dependencias:

	npm install

2. Inicie o projeto:

	npm start

3. No menu do Expo:

- Pressione a para abrir Android Emulator
- Pressione i para abrir iOS Simulator (apenas macOS)
- Pressione w para abrir no navegador
- Ou escaneie o QR Code com o app Expo Go

## Scripts disponiveis

- npm start: inicia o servidor Expo
- npm run android: abre direto no Android
- npm run ios: abre direto no iOS
- npm run web: abre a versao web

## Estrutura do projeto

- App.js: tela principal com formulario, calculo do IMC e diagnostico
- index.js: ponto de entrada da aplicacao
- app.json: configuracoes do Expo
- assets/: icones e arquivos visuais do app

## Classificacao de IMC usada no app

- Menor que 18.5: Magreza
- Entre 18.5 e 24.99: Normal
- Entre 25 e 29.99: Sobrepeso
- Entre 30 e 34.99: Obesidade grau I
- Entre 35 e 39.99: Obesidade grau II
- Maior ou igual a 40: Obesidade grau III

## Melhorias sugeridas

- Validar entradas invalidas (ex.: altura zero)
- Melhorar mensagens de erro para o usuario
- Ajustar textos e nomes de funcoes para padrao consistente
- Adicionar testes

## Autor

Projeto criado por Karyan.
