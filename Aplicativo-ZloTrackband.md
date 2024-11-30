# Aplicativo ZloTrackband

## Descrição do Projeto

Este é o aplicativo **ZloTrackband**, desenvolvido para gerenciar as pulseiras de auxílio para pessoas dependentes. Através deste aplicativo, o **responsável** pode gerenciar as pulseiras adquiridas, acompanhar a localização dos dependentes, editar dados de perfil e interagir com a pulseira por meio de NFC.

### Funcionalidades Principais:

- **Cadastro/Login:** O responsável pode se cadastrar, fazer login ou recuperar a senha.
- **Home:** Exibe os dependentes cadastrados e permite editar, excluir ou trocar dependentes.
- **Perfil:** Permite que o responsável altere seus dados de usuário.
- **Interação com Pulseira:** O aplicativo solicita a inserção de uma URL no chip NFC da pulseira ao manipular os dados de dependentes.
- **Notificações:** O responsável pode acessar as notificações da conta.
- **Mapa de Localizações:** Exibe um mapa com as últimas localizações do dependente.
- **Trocar senha:** Permite o usuário alterar a senha, por meio de uma confirmação de código pelo e-mail.

---

## Tecnologias Utilizadas

- **React Native:** Framework utilizado para o desenvolvimento do aplicativo.
- **React Navigation:** Para a navegação entre as telas.
- **React Native NFC Manager:** Para interagir com os chips NFC das pulseiras.
- **Axios:** Para requisições HTTP.
- **React Native Toast Message:** Para exibição de mensagens de notificação.
- **React Native Gesture Handler e Animatable:** Para animações e gestos no aplicativo.

---

## Instalação

Siga as etapas abaixo para rodar o projeto localmente:

### 1. Clonar o repositório

Primeiro, faça o clone do repositório para o seu ambiente local:

```bash
git clone https://github.com/WesleySardi/projeto-conclusao-curso-mobile.git
```

### 2. Navegar até a pasta do projeto

```bash
cd projeto-conclusao-curso-mobile
```

### 3. Instalar as dependências

Instale as dependências utilizando o NPM ou Yarn.

- Usando NPM:

```bash
npm install
```

- Usando Yarn:

```bash
yarn install
```

### 4. Rodar o projeto no Android ou iOS

- Para rodar o projeto no **Android**:

```bash
npm run android
```

- Para rodar o projeto no **iOS** (caso esteja no macOS):

```bash
npm run ios
```

---

## Fluxo de Uso

### 1. Cadastro/Esqueceu a Senha/Login

Ao iniciar o aplicativo, o responsável deve se cadastrar ou fazer login com suas credenciais. Caso tenha esquecido a senha, há uma opção de recuperação.

### 2. Home - Gerenciar Dependentes

Após o login, o responsável é direcionado para a tela inicial, onde pode visualizar uma lista de dependentes cadastrados. O responsável pode:

- **Cadastrar um novo dependente**
- **Editar dados de um dependente**
- **Excluir um dependente**
- **Trocar o dependente**

### 3. Perfil

O responsável pode acessar seu perfil a qualquer momento e alterar seus dados pessoais.

### 4. Interação com a Pulseira

Ao editar ou manipular os dados de um dependente, o aplicativo solicita que o responsável insira uma **URL** no chip NFC da pulseira. O NFC é gerenciado pelo **React Native NFC Manager**.

### 5. Notificações

O responsável pode acessar suas notificações e ficar informado sobre atividades ou atualizações relacionadas aos dependentes.

### 6. Mapa de Localizações

O aplicativo exibe um mapa com as últimas localizações registradas dos dependentes. A localização é atualizada e visível para o responsável em tempo real.

### 7. Alteração de Senha

O responsável pode alterar a senha caso insira o código que é enviado para o seu e-mail. Ao alterar a senha ele é redirecionado à Home para continuar o fluxo.

---

## Estrutura de Pastas

Aqui está a estrutura de pastas do projeto:

```
testeNfcZlo/
├── android/                  # Configurações e arquivos do Android
├── ios/                      # Configurações e arquivos do iOS
├── src/
│   ├── components/           # Componentes React Native
│   ├── screens/              # Telas do aplicativo
│   ├── navigation/           # Navegação do aplicativo
│   ├── services/             # Serviços para chamadas de APIs externas
│   ├── urls/                 # Arquivo com as URLs utilizadas nas APIs
│   ├── App.js                # Componente principal
│   ├── index.js              # Ponto de entrada do aplicativo
├── package.json
└── README.md

```

---

## Autenticação

Todo o fluxo possui monitoração constante por Token JWT providenciado pelo serviço de autenticação. Caso o token expire, o usuário é redirecionado para a tela de login para atualizar o seu token novamente.

## Componentes

Os componentes principais do aplicativo são: 

- Header
- Footer
- Drawer

Estes são utilizados em grande parte das telas, mantendo o fluxo coerente e ágil.

# Conclusão

As informações acima mostram a estrutura do aplicativo e como ele funciona se relacionando com os outros serviços.
