**Disciplina:** Projeto de Software
<br>
**Professor:** Ana Claudia Rossi
<br>
**Aluno:** Caio Augusto Ferreira Belom
<br>
**RA:** 10743308

## Diagrama de Classes de Domínio

<p align="center">
<img src="https://github.com/user-attachments/assets/b832cb86-556d-4f2b-9ffb-5ba8e330ab28" width="1000"/>
</p>

O diagrama de classes de domínio foi elaborado a partir da análise do cenário do sistema Feira Fresca, identificando as principais entidades envolvidas no processo de assinatura do serviço.

Foram modeladas classes como Assinante, Assinatura, PlanoAssinatura, Produto, CestaSemanal, Pagamento e EnderecoEntrega, representando os conceitos centrais do domínio do problema.

O processo inicia com o Assinante, que realiza a validação por meio da classe VerificacaoSMS e, em seguida, efetua uma Assinatura, associada a um PlanoAssinatura. A partir dessa assinatura, é gerada uma CestaSemanal, composta por vários ItemCesta, que referenciam os Produtos escolhidos.

Além disso, foi considerado o conceito de sazonalidade por meio das classes CatalogoSemanal e ItemCatalogo, que representam os produtos disponíveis em determinado período, incluindo informações como preço e disponibilidade.

O pagamento da assinatura é representado pela classe Pagamento, que está associada ao CartaoCredito utilizado na transação. Ao final do processo, é gerado um Protocolo como confirmação da operação realizada.

O modelo foi construído seguindo os princípios da orientação a objetos, buscando alta coesão e baixo acoplamento entre as classes, além de representar fielmente as regras de negócio do sistema.



## Dicionário de Classes de Domínio

- **Assinante**: representa o usuário que realiza a assinatura do serviço.
- **VerificacaoSMS**: responsável pela validação do assinante por meio de código enviado via SMS.
- **Assinatura**: representa a contratação do serviço pelo assinante.
- **PlanoAssinatura**: define as regras e limites da assinatura.
- **CatalogoSemanal**: representa os produtos disponíveis em determinado período.
- **ItemCatalogo**: representa a oferta de um produto no catálogo, incluindo preço e disponibilidade.
- **Produto**: representa um item comercializado.
- **CestaSemanal**: representa o conjunto de produtos selecionados pelo assinante.
- **ItemCesta**: representa um produto dentro da cesta com sua quantidade.
- **EnderecoEntrega**: representa o local de entrega da cesta.
- **Pagamento**: representa a transação financeira da assinatura.
- **CartaoCredito**: representa os dados do cartão utilizado no pagamento.
- **Protocolo**: representa a confirmação da assinatura realizada.

## Vídeo Explicativo

Link do vídeo:
https://drive.google.com/file/d/10gTtXT6JGr6nuRs8aG9_owjyHZzD2BDH/view?usp=sharing