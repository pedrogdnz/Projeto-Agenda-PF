# 📸 Agenda do Estúdio de Fotos

<div align="center">
  <img width="851" height="315" alt="Banner do projeto" src="https://github.com/user-attachments/assets/716a9454-e3ae-432b-96ea-34095902ee00" />
</div>

<br>

<div align="center">

![Status](http://img.shields.io/static/v1?label=STATUS&message=EM%20DESENVOLVIMENTO&color=GREEN&style=for-the-badge)
![Flutter](https://img.shields.io/badge/Flutter-3.41.9-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)

</div>

<br>

## Sumário

1. [Sobre](#sobre)
2. [Funcionalidades](#funcionalidades)
3. [Tecnologias e versões](#tecnologias-e-versões)
4. [Softwares necessários](#softwares-necessários)
5. [Conteúdo da mídia de entrega](#conteúdo-da-mídia-de-entrega)
6. [Instalação passo a passo — Windows 11](#instalação-passo-a-passo--windows-11)
7. [Instalação passo a passo — Linux (Pop!_OS / Debian)](#instalação-passo-a-passo--linux-pop_os--debian)
8. [Configuração do Firebase](#configuração-do-firebase)
9. [Compilar e executar](#compilar-e-executar)
10. [Estrutura do projeto](#estrutura-do-projeto)
11. [Autores](#autores)

## Sobre

Aplicativo mobile para reserva de horários do estúdio de fotografia do curso de **Processos Fotográficos (PF)** do **IFPR – Campus Curitiba**. Alunos do integrado e do subsequente consultam o calendário e reservam horários; administradores configuram o ano letivo e acompanham as reservas.

## Funcionalidades

**Aluno**

- Cadastro e login por e-mail/senha ou conta Google institucional (`@estudantes.ifpr.edu.br`)
- Reserva de horário com escolha de data, fundo (branco ou preto), horário e professor responsável
- Consulta e cancelamento das próprias reservas
- Perfil com foto

**Administrador**

- Configuração do ano letivo (férias, feriados e horários de atendimento)
- Gestão de alunos, administradores e reservas

## Tecnologias e versões

| Item | Versão / detalhe |
|---|---|
| Linguagem de programação | **Dart 3.11.5** |
| Framework | **Flutter 3.41.9** (canal *stable*; já inclui o Dart 3.11.5) |
| Plataforma-alvo | **Android** (executado em emulador ou aparelho físico) |
| Backend | Firebase Authentication e Cloud Firestore (serviços em nuvem; **não há banco de dados para instalar na máquina**) |
| Arquitetura | MVVM (View → ViewModel → Repository → Service) |
| IDE | Visual Studio Code **1.114.0** + extensões *Dart* e *Flutter* |
| SDK Android e emulador | Android Studio `<PREENCHER: versão usada pela equipe>` |
| Sistemas operacionais dos desenvolvedores | Windows 11; Linux Pop!_OS 24.04 LTS; Linux Debian 13 (Trixie) |

## Softwares necessários

Lista completa do que precisa estar instalado para abrir o código-fonte, compilar e executar o sistema. Os instaladores estão na pasta `instaladores/` da mídia (ver [Conteúdo da mídia](#conteúdo-da-mídia-de-entrega)).

| # | Software | Versão | Para que serve | Obrigatório |
|---|---|---|---|---|
| 1 | **Git** | `<PREENCHER: versão>` | Exigido pelo Flutter para funcionar; também usado para clonar o repositório | Sim |
| 2 | **Flutter SDK** | 3.41.9 (stable) — inclui o Dart 3.11.5 | Framework e compilador do aplicativo | Sim |
| 3 | **Android Studio** | `<PREENCHER: versão>` | Fornece o Android SDK, o emulador e o JDK (JetBrains Runtime embutido — **não é preciso instalar outro Java**) | Sim |
| 4 | **Componentes do Android SDK** (instalados pelo *SDK Manager* do Android Studio) | Versão sugerida pelo `flutter doctor` | *Android SDK Platform*, *Build-Tools*, *Command-line Tools*, *Platform-Tools*, *Android Emulator* e uma imagem de sistema **com Google Play** | Sim |
| 5 | **Visual Studio Code** | 1.114.0 | IDE para abrir e editar o código-fonte | Sim |
| 6 | **Extensão Dart** (`Dart-Code.dart-code`) para o VS Code | A mais recente compatível com o VS Code 1.114.0 | Suporte à linguagem Dart | Sim |
| 7 | **Extensão Flutter** (`Dart-Code.flutter`) para o VS Code | A mais recente compatível com o VS Code 1.114.0 | Executar/depurar o app pelo VS Code | Sim |
| 8 | Node.js (LTS), Firebase CLI e FlutterFire CLI | LTS atual | **Somente** se for usar um projeto Firebase próprio (ver [Caminho B](#caminho-b--usar-um-projeto-firebase-próprio)) | Não |

**Não são necessários:** Visual Studio (apenas para apps Windows desktop), Google Chrome (apenas para Flutter Web), Xcode, nenhum SGBD local (o banco é o Cloud Firestore, na nuvem).

## Conteúdo da mídia de entrega

```text
📀 MIDIA/
├── README.md                      ← este arquivo
├── codigo-fonte/
│   └── agendapf/                  ← projeto Flutter completo
├── instaladores/
│   ├── windows/
│   │   ├── Git-*-64-bit.exe
│   │   ├── flutter_windows_3.41.9-stable.zip
│   │   ├── android-studio-*-windows.exe
│   │   └── VSCodeUserSetup-x64-1.114.0.exe
│   ├── linux/
│   │   ├── flutter_linux_3.41.9-stable.tar.xz
│   │   ├── android-studio-*-linux.tar.gz
│   │   └── code_1.114.0*_amd64.deb
│   ├── extensoes-vscode/
│   │   ├── Dart-Code.dart-code-*.vsix
│   │   └── Dart-Code.flutter-*.vsix
│   └── opcional-caminho-b/
│       └── node-lts-*.msi / .tar.xz   (Node.js, para Firebase CLI)
└── configuracao-firebase/
    └── google-services.json           ← arquivo de configuração do projeto Firebase da equipe
```

Fontes oficiais dos instaladores: Flutter ([https://docs.flutter.dev/install/archive](https://docs.flutter.dev/install/archive)), Android Studio ([https://developer.android.com/studio](https://developer.android.com/studio)), Git ([https://git-scm.com/downloads](https://git-scm.com/downloads)), VS Code ([https://code.visualstudio.com/updates](https://code.visualstudio.com/updates)), extensões ([https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter](https://marketplace.visualstudio.com/items?itemName=Dart-Code.flutter) e `...itemName=Dart-Code.dart-code`).

## Instalação passo a passo — Windows 11

Execute os comandos no **PowerShell**. Faça as instalações na ordem abaixo.

**1. Git.** Execute `instaladores\windows\Git-*-64-bit.exe` e aceite as opções padrão.

**2. Visual Studio Code e extensões.**

1. Execute `VSCodeUserSetup-x64-1.114.0.exe` e aceite as opções padrão.
2. Instale as extensões (a partir da pasta `instaladores\extensoes-vscode`):

```powershell
code --install-extension .\Dart-Code.dart-code-*.vsix
code --install-extension .\Dart-Code.flutter-*.vsix
```

(Alternativa: no VS Code, aba *Extensões → ⋯ → Install from VSIX…*.)

**3. Flutter SDK 3.41.9.** O caminho de instalação **não** pode ter espaços nem acentos.

```powershell
Expand-Archive -Path .\flutter_windows_3.41.9-stable.zip -DestinationPath C:\src
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path","User") + ";C:\src\flutter\bin", "User")
```

Feche e abra o PowerShell novamente e confira com `flutter --version` (deve mostrar *Flutter 3.41.9* e *Dart 3.11.5*). Na primeira execução o Flutter baixa artefatos adicionais (requer internet).

**4. Modo de Desenvolvedor do Windows** (necessário para compilar plugins do Flutter):

```powershell
start ms-settings:developers
```

Ative a chave *Modo de Desenvolvedor*.

**5. Android Studio, SDK e emulador.**

1. Execute `android-studio-*-windows.exe` e aceite as opções padrão.
2. Na primeira abertura, escolha o assistente **Standard** (instala o Android SDK e o emulador).
3. Se o Android Studio ou o emulador pedirem, ative o recurso do Windows **Plataforma de Hipervisor do Windows** (*Painel de Controle → Programas → Ativar ou desativar recursos do Windows*) e reinicie o computador.
4. Em *More Actions → SDK Manager*:
   - Aba **SDK Platforms**: marque a versão de *Android SDK Platform* recente indicada pelo `flutter doctor`;
   - Aba **SDK Tools**: marque *Android SDK Build-Tools*, *Android SDK Command-line Tools (latest)*, *Android SDK Platform-Tools* e *Android Emulator*. Clique em *Apply*.
5. Crie o emulador em *More Actions → Virtual Device Manager → Create Device*: escolha um aparelho (ex.: Pixel 7) e uma imagem de sistema recente (ex.: Android 14, API 34 ou superior) **que tenha o ícone do Google Play** (não use imagens "Google APIs" nem AOSP — o login com Google não funciona nelas).

**6. Aceitar as licenças e validar o ambiente.**

```powershell
flutter doctor --android-licenses
flutter doctor -v
```

Responda `y` às licenças. No resultado do `flutter doctor -v`, os itens **Flutter**, **Android toolchain**, **Android Studio** e **VS Code** devem estar com ✓. Avisos sobre *Visual Studio* e *Chrome* podem ser ignorados.

**7. Copiar o código-fonte** da mídia para uma pasta sem espaços nem acentos, por exemplo `C:\projetos\agendapf`.

## Instalação passo a passo — Linux (Pop!_OS / Debian)

Testado no Pop!_OS 24.04 LTS e no Debian 13 (Trixie). Execute no terminal, a partir da pasta `instaladores/linux`.

```bash
# 1) Dependências básicas (inclui o Git)
sudo apt update
sudo apt install -y git curl unzip xz-utils zip libglu1-mesa

# 2) Flutter 3.41.9
mkdir -p ~/development
tar -xf flutter_linux_3.41.9-stable.tar.xz -C ~/development
echo 'export PATH="$HOME/development/flutter/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
flutter --version        # deve mostrar Flutter 3.41.9 • Dart 3.11.5

# 3) VS Code 1.114.0 e extensões
sudo apt install -y ./code_1.114.0*_amd64.deb
code --install-extension ../extensoes-vscode/Dart-Code.dart-code-*.vsix
code --install-extension ../extensoes-vscode/Dart-Code.flutter-*.vsix

# 4) Android Studio
sudo tar -xzf android-studio-*-linux.tar.gz -C /opt
/opt/android-studio/bin/studio.sh
```

Depois:

1. No assistente do Android Studio, escolha **Standard** e, em *SDK Manager*, instale os mesmos componentes descritos no passo 5 do Windows. Crie o emulador com imagem **Google Play** (idem).
2. Aceleração do emulador (KVM): confirme que `ls -l /dev/kvm` existe (se não, habilite a virtualização na BIOS/UEFI) e adicione seu usuário ao grupo `kvm`, depois faça logout/login:

```bash
sudo adduser $USER kvm
```

3. Se o Flutter não encontrar o Android Studio:

```bash
flutter config --android-studio-dir=/opt/android-studio
```

4. Aceite as licenças e valide:

```bash
flutter doctor --android-licenses
flutter doctor -v
```

5. Copie o código-fonte da mídia para uma pasta sem espaços, por exemplo `~/projetos/agendapf`.

## Configuração do Firebase

O aplicativo usa um projeto Firebase (Authentication + Cloud Firestore). Há dois caminhos.

### Caminho A — usar o projeto Firebase da equipe (recomendado para avaliação)

Não exige conta Firebase nem Firebase CLI.

1. Copie `configuracao-firebase/google-services.json` da mídia para `agendapf/android/app/google-services.json`.
2. O arquivo `lib/data/services/firebase/firebase_options.dart` já acompanha o código-fonte e aponta para o mesmo projeto.
3. Pronto: siga para [Compilar e executar](#compilar-e-executar).

> **Login com Google em uma máquina nova:** o Google só autentica aplicativos cujo certificado de depuração (SHA-1) esteja cadastrado no projeto Firebase. Na máquina de avaliação esse certificado é diferente do da equipe, então o botão **"Entrar com Google"** pode falhar. Isso **não impede a avaliação**: o cadastro e o login por **e-mail e senha** funcionam normalmente. Para habilitar o Google, veja o item *Login com Google* na configuração do Firebase.

### Caminho B — usar um projeto Firebase próprio

1. Instale o **Node.js (LTS)** (`instaladores/opcional-caminho-b`) e, em seguida:

```bash
npm install -g firebase-tools
dart pub global activate flutterfire_cli
firebase login
```

(Adicione `%LOCALAPPDATA%\Pub\Cache\bin` — Windows — ou `~/.pub-cache/bin` — Linux — ao `PATH`.)

2. No [Console do Firebase](https://console.firebase.google.com/), crie um projeto e ative:
   - **Authentication → Método de login:** *E-mail/senha* e *Google* (informe um e-mail de suporte);
   - **Firestore Database:** criar banco na edição **Standard**, em **modo de produção**.
3. Em **Firestore Database → Regras**, cole o conteúdo do arquivo `firestore.rules` (raiz do projeto) e clique em **Publicar**.
4. Em *Configurações do projeto → Seus apps*, registre um app **Android** com o *applicationId* definido em `android/app/build.gradle.kts` (confira o valor no arquivo) e adicione o **SHA-1** de depuração.
5. Na raiz do projeto, gere a configuração do FlutterFire apontando para o local usado pelo código:

```bash
flutterfire configure --project=<ID_DO_SEU_PROJETO> --platforms=android --out=lib/data/services/firebase/firebase_options.dart
```

6. Baixe o `google-services.json` do app Android e salve em `android/app/google-services.json`.
7. Em `lib/data/services/firebase/firebase_auth_service.dart`, substitua o valor de `serverClientId` pelo **Web client ID** do seu projeto (*Authentication → Método de login → Google*).

## Compilar e executar

1. Abra a pasta do projeto no VS Code (`File → Open Folder…` ou `code C:\projetos\agendapf`).
2. Baixe as dependências (o VS Code faz isso automaticamente ao abrir; ou manualmente):

```bash
flutter pub get
```

3. Inicie o emulador (pelo *Virtual Device Manager* do Android Studio ou com `flutter emulators --launch <id>`) e confirme que ele aparece em:

```bash
flutter devices
```

4. Compile e execute:

```bash
flutter run
```

Na primeira vez a compilação demora vários minutos (download do Gradle e das bibliotecas). Também é possível executar pelo VS Code com **F5**, selecionando o emulador na barra inferior.

5. (Opcional) Gerar o arquivo instalável:

```bash
flutter build apk --debug
```

O APK é gerado em `build/app/outputs/flutter-apk/app-debug.apk`.

## Estrutura do projeto

```text
lib/
├── main.dart                          ← inicialização (Firebase, idioma pt_BR)
├── core/utils/                        ← utilitários
├── data/
│   ├── models/                        ← Aluno, Administrador, Horario, Reserva, DataBloqueada, ...
│   ├── repositories/                  ← regras de negócio (Auth, Agenda, Aluno, Administrador, ...)
│   └── services/
│       ├── abstract/                  ← contratos (interfaces) de acesso a dados
│       └── firebase/                  ← implementações com Firebase Auth e Cloud Firestore
└── presentation/
    ├── auth/                          ← tela inicial, login e cadastro
    ├── aluno/                         ← calendário, reserva, minhas reservas, perfil
    ├── admin/                         ← painel, ano letivo, horários gerais, alunos, perfil
    ├── administradores/               ← gestão de administradores e de reservas
    ├── shared/ e widgets/             ← componentes reutilizáveis
    └── utils/                         ← validadores e cores
```

## Autores

- Pedro Guerreiro Diniz
- Shauane Eliza Santos da Cunha
- Thiago Vinícius Braga Aksenen
