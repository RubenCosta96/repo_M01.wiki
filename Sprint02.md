# Processo de modelação do negócio

<div align="justify">

Um proprietário requesita um serviço que será analisado e encaminhado para o seu prestador. O prestador depois de fazer a sua análise, pode aprovar ou reprovar a proposta de serviço. Se o serviço for aprovado, o proprietário poderá também analisar a proposta feita por parte do prestador e assim, concluir se faz sentido. Na eventualidade de a proposta ser aprovada, é realizado o serviço e posteriormente o seu pagamento. Uma vez que o proprietário estiver com interesse no serviço mas não o achar justo, pode efetuar uma contraproposta que poderá ser aceite ou não pelo prestador. Caso seja aceite, o serviço é prestado tal como o seu pagamento. Caso contrário, não será efetuado o serviço nem o seu pagamento. No cenário em que a proposta do prestador de serviço seja recusada pelo proprietário, o serviço também não será efetuado. Se o serviço for aceite pelo prestador mas não fizer sentido ao proprietário e este recusar, o serviço não é efetuado. No entanto, caso o serviço seja recusado pelo prestador de serviço logo na fase inicial, este não acontece.

![BPMN](https://github.com/RubenCosta96/repo_M01/assets/120483588/f1d32725-9b44-4dba-90b9-0d9585a96b42)

# Modelo de domínio

Este diagrama de classes realizado em UML tem como objetivo apresentar as entidades presentes neste modelo de negócio. O qual irá ajudar os stakeholders a perceber o funcionamento interno da empresa.

## Diagrama

![DigramaClasses](https://github.com/RubenCosta96/repo_M01/assets/120483584/90dc2f43-4fce-4cb7-84fc-a0b7dd6117be)

## Definições

**Proprietário** - Cliente que é o proprietário do imóvel e está em busca dos serviços oferecidos pela empresa.

**Propriedade** - Imóvel no qual o proprietário deseja realizar um serviço por meio da empresa.

**Pedido** - Necessidade específica que o proprietário procura satisfazer na empresa, seja relacionada à manutenção, reforma, ou qualquer outro serviço relacionado ao imóvel.

**Tipo de Área** - Descrição que especifica a categoria ou a natureza da área na qual o serviço se encaixa.

**Prestador de Serviço** - Profissional designado pela empresa para efetuar as tarefas e cumprir as demandas de serviço no imóvel do proprietário.

**Recibo** - Comprovativo de um pagamento ou a realização de uma transação, contendo informações essenciais como datas, valores e detalhes da transação.

**Fatura** - Documento detalhado emitido pelo prestador de serviços, que lista os itens, quantidades, preços e o valor total devido, geralmente usado para cobranças e fins contáveis.

**Serviço Contratado** - Qualquer serviço ou trabalho que o proprietário contrata para realizar em um imóvel a fim de melhorar, modificar ou renovar sua estrutura.

**Orçamento** - Estimativa de custos para um serviço desejado pelo proprietário, indicando os recursos necessários.

**Pagamento** - Transação financeira feita pelo proprietário ao prestador de serviços, remunerando pelo trabalho realizado.

***

[Página Inicial](Home)