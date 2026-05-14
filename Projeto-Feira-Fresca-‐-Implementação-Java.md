**Disciplina:** Projeto de Software
<br>
**Professor:** Ana Claudia Rossi
<br>
**Aluno:** Caio Augusto Ferreira Belom
<br>
**RA:** 10743308

# Projeto Feira Fresca - Implementação Java


O sistema Feira Fresca foi implementado em Java com base nos diagramas UML desenvolvidos anteriormente, garantindo correspondência entre os modelos de análise e projeto e o código produzido.

A implementação foi organizada utilizando a separação entre boundary, control e entity.

---

# Estrutura do Projeto

O projeto foi dividido nos seguintes packages:

* boundary
* control
* entity

## boundary

Responsável pela interação com o usuário no terminal.

Classe implementada:

* TelaConsole

## control

Responsável pelas regras de negócio e fluxo principal do sistema.

Classe implementada:

* ControladorAssinatura

## entity

Responsável pelas entidades do domínio do sistema.

Classes implementadas:

* Assinante
* PlanoAssinatura
* Produto
* CestaSemanal
* EnderecoEntrega
* CartaoCredito
* Pagamento
* Protocolo
* VerificacaoSMS

---

# Persistência de Dados

Foi utilizada persistência em arquivos .txt.

Arquivos utilizados:

* assinantes.txt
* assinaturas.txt

O arquivo assinantes.txt armazena os números de celular cadastrados no sistema.

O arquivo assinaturas.txt armazena os dados completos das assinaturas realizadas, incluindo plano, endereço, pagamento e protocolo.

---

# Funcionalidades Implementadas

* cadastro de assinante
* validação de número já cadastrado
* aceite obrigatório dos termos
* envio de código SMS
* reenvio de código SMS
* validação de código SMS
* seleção de plano
* seleção de frutas, legumes e verduras
* validação de limite conforme plano
* cadastro de endereço
* processamento de pagamento
* geração de protocolo
* persistência de dados

---

# Relação entre UML e Código

As mensagens representadas no Diagrama de Sequência foram implementadas como métodos Java.

As classes definidas no Diagrama de Projeto foram implementadas utilizando a separação entre boundary, control e entity.

A aplicação foi estruturada para manter correspondência direta entre os diagramas UML e o comportamento implementado no código.

---

# Estrutura do Projeto no IntelliJ

<img width="429" height="606" alt="Captura de Tela (179)" src="https://github.com/user-attachments/assets/66a661ef-22c2-4b66-a12e-552dd33b34ad" />

---

# Execução do Sistema

<p align="center">
  <img src="https://github.com/user-attachments/assets/ce420f60-9615-4e38-be17-b7b66666f321" width="1000"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/8f598b02-7c3f-45ae-a89f-d93061c471c4" width="1000"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/7c107c0a-8d4b-44a9-8470-992fb51856a9" width="1000"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/7c107c0a-8d4b-44a9-8470-992fb51856a9" width="1000"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/ceb90195-5cf3-4d35-871d-0e85555adba7" width="1000"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/85f14ad5-bc88-40f9-b653-6843b2edc1e1" width="1000"/>
</p>

---

# Persistência

<p align="center">
  <img src="https://github.com/user-attachments/assets/c959b638-6c18-4e44-b7dc-557f408abeb5" width="1000"/>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/572feb7c-2054-48ed-a2c4-8d73be458248" width="1000"/>
</p>

---

# GitHub

(INSERIR LINK DO REPOSITÓRIO)

---

## Vídeo Explicativo

https://drive.google.com/file/d/17lNRa7_bxt2zgdcjoSS_fFzrV9aKbvRu/view?usp=sharing
