# ChangeColor

Aplicativo Android simples que muda a cor de fundo da tela ao clicar em um botão.

## 📱 Descrição

ChangeColor é um aplicativo Android desenvolvido em Kotlin que demonstra como alterar programaticamente a cor de fundo de uma View. Ao clicar no botão flutuante (FAB), a cor de fundo da tela muda aleatoriamente entre um conjunto pré-definido de cores.

## 🎯 Funcionalidades

- Interface minimalista com um botão flutuante centralizado
- Alteração aleatória da cor de fundo entre 6 cores diferentes:
  - Vermelho
  - Verde
  - Azul
  - Amarelo
  - Magenta
  - Ciano
- Design responsivo usando ConstraintLayout

## 🛠️ Tecnologias Utilizadas

- Kotlin
- Android SDK
- AndroidX
- Material Design Components
- ConstraintLayout

## 📋 Pré-requisitos

- Android Studio
- SDK do Android API 24 ou superior
- Dispositivo Android ou Emulador

## 🚀 Como Executar

1. Clone este repositório
2. Abra o projeto no Android Studio
3. Compile e execute o aplicativo

## 📁 Estrutura do Projeto

```
app/
├── src/
│   ├── main/
│   │   ├── java/com/marcosudia/changecolor/
│   │   │   └── MainActivity.kt
│   │   ├── res/
│   │   │   ├── layout/
│   │   │   │   └── activity_main.xml
│   │   │   └── ...
│   │   └── AndroidManifest.xml
│   └── ...
├── build.gradle.kts
└── ...

```

## 🧠 Como Funciona

O aplicativo possui uma Activity principal que contém:
- Uma ConstraintLayout que serve como container principal
- Um FloatingActionButton que ao ser clicado altera a cor de fundo do container

Quando o usuário clica no botão, o aplicativo:
1. Seleciona aleatoriamente uma cor de um array predefinido
2. Aplica essa cor como background do layout principal

## 🤝 Contribuição

Contribuições são bem-vindas! Para mudanças importantes, por favor abra uma issue primeiro para discutir o que você gostaria de mudar.

## 📄 Licença

Este projeto está licenciado sob a licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.
