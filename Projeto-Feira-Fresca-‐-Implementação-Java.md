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

(INSERIR PRINT DO TERMINAL FUNCIONANDO)

---

# Persistência

<img width="212" height="141" alt="Captura de Tela (180)" src="https://github.com/user-attachments/assets/c959b638-6c18-4e44-b7dc-557f408abeb5" />
<img width="613" height="359" alt="Captura de Tela (181)" src="https://github.com/user-attachments/assets/572feb7c-2054-48ed-a2c4-8d73be458248" />

---

# GitHub

(INSERIR LINK DO REPOSITÓRIO)

---

## Vídeo Explicativo

https://drive.google.com/file/d/17lNRa7_bxt2zgdcjoSS_fFzrV9aKbvRu/view?usp=sharing
