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

<p align="center">
  <img src="https://github.com/user-attachments/assets/7b8d23d2-cacd-455c-953a-bf7a4c35fb54" width="1000"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/fd7c22e5-9dc4-405c-b73e-dc27c5b9a51d" width="1000"/>
</p>

## Cenário 2 - Validação de SMS
Neste cenário, o usuário informa o código recebido e o sistema valida o código, confirmando o acesso e liberando os planos.

<p align="center">
  <img src="https://github.com/user-attachments/assets/ad7a84d4-51f3-4840-a932-26f6a592f6f5" width="1000"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/9e3e9e21-0f65-4d62-b974-21de0ca6bf45" width="1000"/>
</p>

## Cenário 3 - Escolha de Plano
Neste cenário, o usuário seleciona um plano e o sistema consulta os dados do plano e disponibiliza o catálogo de produtos.

<p align="center">
  <img src="https://github.com/user-attachments/assets/cace77b1-0d04-4886-a39f-1f8be2106c86" width="1000"/>
</p>

## Cenário 4 - Seleção de Produtos
Neste cenário, o usuário escolhe os produtos e o sistema valida a disponibilidade e cria a cesta semanal.
## Cenário 5 - Endereço e Pagamento
Neste cenário, o usuário informa o endereço, o sistema registra os dados e processa o pagamento com validação do cartão.
## Cenário 6 - Confirmação da Assinatura
Neste cenário, o sistema gera um protocolo e apresenta a confirmação final da assinatura ao usuário.