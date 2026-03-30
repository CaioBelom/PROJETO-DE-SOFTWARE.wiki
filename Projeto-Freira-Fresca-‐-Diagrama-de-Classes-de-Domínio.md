# Modelo de Domínio

<p align="center">
<img src="https://github.com/user-attachments/assets/b832cb86-556d-4f2b-9ffb-5ba8e330ab28" width="1000"/>
</p>


## Dicionário de Classes

1° Assinante: Representa o cliente do sistema. Armazena dados de identificação e contato, além de controlar se o utilizador já validou o seu dispositivo móvel e aceitou os termos de uso para operar na plataforma.

2° VerificacaoSMS: Entidade de segurança responsável por gerir o processo de autenticação de dois fatores. Regista o código enviado ao telemóvel do assinante e o estado da validação (pendente ou concluída).

3° Assinatura: A classe principal do domínio. Representa o contrato de serviço ativo entre o cliente e a empresa. Ela centraliza as regras de periodicidade, pagamentos e é a "dona" das cestas semanais e protocolos.

4° PlanoAssinatura: Define os moldes do serviço contratado. Contém as regras de negócio fixas, como o valor da mensalidade e a quantidade máxima permitida de cada categoria (frutas, legumes e verduras) que o cliente pode escolher.

5° EnderecoEntrega: Armazena as informações geográficas para a logística de distribuição. Permite que o sistema saiba onde entregar a cesta e se aquele endereço deve ser guardado para futuras renovações.

6° CatalogoSemanal: Representa a "vitrine" ativa do sistema para uma determinada semana. É uma entidade sazonal que agrupa os produtos que os fornecedores disponibilizaram para aquele período específico.

7° ItemCatalogo: Atua como um item de inventário temporal. Liga um produto geral a um preço de venda vigente e à quantidade disponível em stock para aquela semana, resolvendo o problema da sazonalidade dos alimentos.

8° Produto: Cadastro base e permanente de alimentos. Classifica os itens por nome e tipo (fruta, legume ou verdura), servindo de referência para os itens do catálogo e validações de limites do plano.

9 °CestaSemanal: Representa a seleção de produtos realizada pelo assinante para uma entrega específica. É uma classe dependente da Assinatura que totaliza os valores dos itens escolhidos.

10 °ItemCesta: Representa a linha de detalhe da escolha do cliente. Armazena a quantidade específica que o utilizador deseja de um determinado item do catálogo (ex: 2kg de laranjas).

11° Pagamento: Entidade financeira que regista a tentativa de cobrança do serviço. Armazena o valor, a data da transação e o estado retornado pela operadora (aprovado, negado ou pendente).

12° CartaoCredito: Contém os dados de faturação necessários para o processamento financeiro. Por questões de segurança e análise de domínio, armazena apenas dados não sensíveis ou mascarados.

13° Protocolo: Entidade gerada automaticamente pelo sistema após a confirmação do fluxo principal. Serve como o comprovativo legal e identificador único da transação para o assinante.

## Descrição das Classes