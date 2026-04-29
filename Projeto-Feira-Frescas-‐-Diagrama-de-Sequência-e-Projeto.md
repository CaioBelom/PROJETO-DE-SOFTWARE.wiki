**Disciplina:** Projeto de Software
<br>
**Professor:** Ana Claudia Rossi
<br>
**Aluno:** Caio Augusto Ferreira Belom
<br>
**RA:** 10743308

# Projeto Feira Fresca - Diagrama de Sequência e Projeto

Nesta etapa foi desenvolvido o Diagrama de Sequência e o Diagrama de Classes de Projeto do caso de uso “Assinatura de Feira”.



Os diagramas representam o fluxo completo do sistema, desde a entrada do usuário até a confirmação da assinatura, garantindo correspondência com o protótipo e com o modelo de domínio.

## Cenário 1 - Cadastro de Celular
Neste cenário, o usuário informa seu número de celular e o sistema gera e envia um código de verificação para iniciar o processo.

<img width="1348" height="220" alt="Captura de Tela (1)" src="https://github.com/user-attachments/assets/69bb2dcc-0e48-4626-ab30-6bd40da3768b" />

## Cenário 2 - Validação de SMS
Neste cenário, o usuário informa o código recebido e o sistema valida o código, confirmando o acesso e liberando os planos.
## Cenário 3 - Escolha de Plano
Neste cenário, o usuário seleciona um plano e o sistema consulta os dados do plano e disponibiliza o catálogo de produtos.
## Cenário 4 - Seleção de Produtos
Neste cenário, o usuário escolhe os produtos e o sistema valida a disponibilidade e cria a cesta semanal.
## Cenário 5 - Endereço e Pagamento
Neste cenário, o usuário informa o endereço, o sistema registra os dados e processa o pagamento com validação do cartão.
## Cenário 6 - Confirmação da Assinatura
Neste cenário, o sistema gera um protocolo e apresenta a confirmação final da assinatura ao usuário.