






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

# Casos de Uso - Aplicativo ZloTrackband

## UC01 - Cadastro de Responsável
### Ator Principal:
Responsável
### Fluxo Principal:
1. O responsável acessa a tela de cadastro.
2. Preenche os dados solicitados (nome, e-mail, senha, etc.).
3. Confirma o cadastro.
4. O sistema cria uma conta para o responsável e redireciona para a tela de login.
### Fluxo Alternativo:
- **UC01.1 - Recuperação de Senha:**
  1. Caso o responsável esqueça a senha, seleciona a opção "Esqueceu a Senha".
  2. Insere o e-mail associado à conta.
  3. O sistema envia um código de recuperação por e-mail.
  4. O responsável insere o código e cria uma nova senha.

---

## UC02 - Login
### Ator Principal:
Responsável
### Fluxo Principal:
1. O responsável acessa a tela de login.
2. Insere as credenciais (e-mail e senha).
3. Confirma o login.
4. O sistema verifica as credenciais e redireciona para a tela inicial (Home).
### Fluxo Alternativo:
- Credenciais inválidas: O sistema exibe uma mensagem de erro e permanece na tela de login.

---

## UC03 - Gerenciar Dependentes
### Ator Principal:
Responsável
### Fluxo Principal:
1. O responsável acessa a tela inicial (Home).
2. Visualiza a lista de dependentes cadastrados.
3. Pode executar as seguintes ações:
   - Cadastrar um novo dependente.
   - Editar os dados de um dependente existente.
   - Excluir um dependente.
   - Trocar o dependente selecionado.
4. O sistema atualiza as informações conforme as ações realizadas.

---

## UC04 - Alterar Perfil do Responsável
### Ator Principal:
Responsável
### Fluxo Principal:
1. O responsável acessa a tela de perfil.
2. Atualiza os dados desejados (nome, e-mail, etc.).
3. Salva as alterações.
4. O sistema confirma a atualização dos dados.

---

## UC05 - Interagir com a Pulseira
### Ator Principal:
Responsável
### Pré-condições:
- A pulseira deve ter um chip NFC funcional.
### Fluxo Principal:
1. O responsável acessa a tela de edição de dados do dependente.
2. Insere ou atualiza a URL no chip NFC da pulseira.
3. Aproxima a pulseira do dispositivo para a gravação da URL.
4. O sistema confirma o sucesso da operação.

---

## UC06 - Visualizar Mapa de Localizações
### Ator Principal:
Responsável
### Fluxo Principal:
1. O responsável acessa a opção de mapa na interface.
2. Visualiza o mapa com as últimas localizações do dependente.
3. O sistema atualiza a localização em tempo real, se aplicável.

---

## UC07 - Receber Notificações
### Ator Principal:
Responsável
### Fluxo Principal:
1. O responsável acessa a seção de notificações.
2. Visualiza as mensagens e alertas disponíveis.
3. Marca notificações como lidas ou remove as notificações antigas.
4. O sistema mantém o histórico de notificações.

---

## UC08 - Alterar Senha
### Ator Principal:
Responsável
### Fluxo Principal:
1. O responsável acessa a opção de "Trocar Senha".
2. Solicita um código de verificação enviado para o e-mail associado.
3. Insere o código e a nova senha.
4. Confirma a alteração.
5. O sistema atualiza a senha e redireciona o responsável para a tela inicial.

---

## UC09 - Sessão Expirada
### Ator Principal:
Responsável
### Fluxo Principal:
1. O responsável utiliza o aplicativo.
2. O token de autenticação JWT expira.
3. O sistema redireciona o responsável para a tela de login.
4. O responsável realiza login novamente para obter um novo token.

# Conclusão

As informações acima mostram a estrutura do aplicativo e como ele funciona se relacionando com os outros serviços.
