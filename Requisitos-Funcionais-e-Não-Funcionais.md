# Requisitos do Aplicativo ZloTrackband

## **Requisitos Funcionais**

1. **Gestão de Usuários**  
   1.1. O aplicativo deve permitir o cadastro de usuários, incluindo informações como nome, e-mail e senha.  
   1.2. O aplicativo deve permitir que os usuários façam login utilizando suas credenciais.  
   1.3. O aplicativo deve oferecer a funcionalidade de redefinição de senha via e-mail.

2. **Monitoramento de Dependentes**  
   2.1. O aplicativo deve permitir o registro de dependentes com informações como nome, idade e condições especiais.  
   2.2. O aplicativo deve exibir um status de localização do dependente.  
   2.3. O aplicativo deve alertar o usuário em caso de eventos críticos, como interação com a pulseira do dependente.

3. **Conexão com Pulseiras**  
   3.1. O aplicativo deve permitir interação NFC com as pulseiras ZloTrackband.  
   3.2. O aplicativo deve sincronizar dados da pulseira, como notificação e atividade recente.

4. **Notificações e Alertas**  
   4.1. O aplicativo deve receber notificações para alertar sobre interações com a pulseira do dependente.  
   4.2. O aplicativo deve permitir excluir notificações.

5. **Interface do Usuário**  
   5.1. O aplicativo deve apresentar um painel principal com resumo das informações de todos os dependentes cadastrados.  
   5.2. O aplicativo deve disponibilizar notificações sobre atividades da pulseira (ex.: atividades, localização).

6. **Integração com Serviços Web**  
   6.1. O aplicativo deve integrar-se com o shop para sincronizar compras realizadas com o download do app.  
   6.2. O aplicativo deve gerar uma url encryptada para a página WEB consumir.

---

## **Requisitos Não Funcionais**

1. **Desempenho**  
   1.1. O aplicativo deve carregar o painel principal em até 5 segundos.  
   1.2. A leitura da pulseira deve ocorrer em menos de 5 segundos após a conexão.

2. **Segurança**  
   2.1. Todas as informações do usuário devem ser protegidas utilizando criptografia quando gravadas na pulseira (ex.: AES para dados locais e HTTPS para comunicações).  
   2.2. O aplicativo deve implementar autenticação segura utilizando tokens JWT.  

3. **Compatibilidade**  
   3.1. O aplicativo deve ser compatível com sistemas operacionais Android.  
   3.2. O aplicativo deve suportar diferentes tamanhos de tela, incluindo smartphones e tablets.

4. **Escalabilidade**  
   4.1. O sistema deve suportar até 5 conexões simultâneas.  
   4.2. O banco de dados deve ser escalável para lidar com grandes volumes de dados históricos.

5. **Usabilidade**  
   5.1. O aplicativo deve ter uma interface intuitiva, com elementos claros e organizados.  
   5.2. O aplicativo deve oferecer suporte a múltiplos tipos de hardware.

6. **Confiabilidade**  
   6.2. Em caso de falha na autenticação JWT, o aplicativo deve encaminhar o usuário para a tela de login para fazer o login novamente.

7. **Manutenibilidade**  
   7.1. O código do aplicativo deve ser modular para facilitar a inclusão de novas funcionalidades.  
   7.2. O aplicativo deve ser compatível com atualizações futuras das APIs utilizadas.

---
