# Modelo de Domínio

<p align="center">
<img src="https://github.com/user-attachments/assets/b832cb86-556d-4f2b-9ffb-5ba8e330ab28" width="1000"/>
</p>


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

## Descrição das Classes