#   Planeamento e desenvolvimento de sprint
Durante o planeamento do sprint, os casos de uso de maior prioridade são detalhados através do desenvolvimento de narrativas. Para preparar o próximo sprint, as UC são divididas em histórias de utilizadores. Para cada caso de uso, o conjunto de histórias de utilizador deve completar o comportamento completo do caso de uso. Este documento também apresenta os artefatos de design de projeto desenvolvidos para apoiar o desenvolvimento de software. Considerando a UC de alta prioridade na tabela de priorização, foi selecionada a UC do ticket de compra (UC1.01).

## Use case: Pedir Serviço (UC1.01)
Para cada Caso de Uso (UC), é necessário desenvolver a narrativa, detalhá-la em histórias de Utilizador menores e elaborar a lista de testes de aceitação.

### Narrativa do UC1.01

|   Fluxo Básico   | Fluxo Alternativo     |
|----------|------|
| 1 Selecionar realizar pedido  | A1.Selecionar prestador preferencial |
| 2 Selecionar tipo imóvel   | A2.Prestadores indisponíveis na data selecionada |
| 3 Introduzir morada imóvel   | A3.Dados cliente em falta  |
| 4 Selecionar data conclusão  | A4.Descriçao pedido incompleta |
| 5 Descrição pedido  | A5. |
| 6 Atualizar dados conta  | A6. |

### User stories para UC1.01
Cada Historia de utilizador forma um item de trabalho que tem um valor claro para o cliente


**US1.1a**  Como um utilizador, quero pedir um serviço para um determinado imóvel.  
**US1.1b**  Como um utilizador, quero pedir um serviço para um imóvel com um prestador de serviço preferencial.  
**US1.1c**  Como um utilizador, quero pedir um serviço para um imóvel quando os dados da minha conta estão incompletos ou a descrição do pedido não esta preenchida.  
**US1.1d**  Como um utilizador, quero pedir um serviço para um imóvel quando não existem prestadores de serviços disponíveis para concluir o servido no prazo introduzido.  

### Planeamento da Sprint
A tabela seguinte inclui todas as histórias do utilizador dos casos de uso que foram anteriormente decompostos. FB representa o Fluxo Básico e A# representa os fluxos alternativos. O Backlog da 3ª Sprint (SB) incluirá os UCS marcados com um "X".



|   UC    |  História Utilizador     |   Fluxos  |  Estimativa  |  5th SB  |
|----------|------|-------|------|------|
| 1.1 Pedir Serviço |1.1a Pedido de serviço padrão | FB  | 4d | x |
| 1.1 Pedir Serviço |1.1b Pedido de serviço com prestador preferencial | FB, A1| 2d | x |
| 1.1 Pedir Serviço |1.1c Dados da conta ou descrição incompletos(a)| FB, A3, A4 | 12h |  |
| 1.1 Pedir Serviço |1.1d Impossibilidade de concluir o serviço no prazo indicado |FB, A2 | 1d | x |

### Testes de Aceitação para US1.1a Pedido de serviço padrão

-   Tentar criar um pedido sem identificar um imóvel.
-   Experimente diferentes tipos de imóveis.
-   Verificar se o pedido foi criado corretamente para o utilizador.
-   Verificar se o pedido se refere à data e imóvel selecionado.
-  Tentar criar pedidos com datas de conclusão variadas: data atual, data anterior e data posterior.


### Testes de Aceitação para US1.1b Pedido de serviço com prestador preferencial

-   Tentar criar pedidos com diferentes prestadores de serviço preferenciais.
-   Verificar se o pedido criado foi associado ao prestador selecionado.
-   Verificar se o utilizador foi notificado da indisponibilidade do prestador preferencial ate a data pretendida.
- ideias: notificar utilizador com uma data valida para o prestador preferencial, notificar o utilizador com um prestador disponível na data inserida.

### Testes de Aceitação para US1.1c Dados da conta ou descrição incompletos(a)

-   Tentar criar um pedido com dados de conta incompletos.
-   Tentar criar um pedido com a descrição incompleta.
-   Verificar se o pedido foi descartado corretamente.
-   Verificar se o utilizador foi notificado com o motivo de o pedido ser descartado.

### Testes de Aceitação para US1.1d Impossibilidade de concluir o serviço no prazo indicado

-   Tentar criar um pedido com uma data anterior a atual.
-   Tentar criar um pedido com uma data muito próxima tendo em conta descrição do pedido.
-   Verificar se o pedido foi descartado corretamente.
-   Verificar se o utilizador foi notificado com o motivo de o pedido ser descartado.

## Mockups da interface

As maquetes de interface ajudam a compreender melhor as funcionalidades a serem criadas.

### Mockups para o UC1.01

A próxima figura apresenta a maquete para o caso de uso "Pedir Serviço". O utilizador acederá ao sistema de pedidos de serviços através da web.

![mockup1 08](https://github.com/RubenCosta96/repo_M01/assets/120483584/f8837103-5427-4d8f-a033-441bd9c96608)

## Diagrama de estado para o pedido

O pedido pode ter estados diferentes de acordo com o diagrama seguinte. Um pedido aberto pode ser cancelado de acordo com as US1.1c e US1.1d. O pedido apenas é valido apos a sua verificação, caso seja validado o mesmo passa a ser valido, caso contrario é cancelado.

![diagramaEstado](https://github.com/RubenCosta96/repo_M01/assets/120483584/9bcaf19a-afa6-49a8-bfb1-b672ba80a87c)


## Use case: Pagamento Prestação (UC1.08)

### Narrativa do UC1.08

|Fluxo Básico | Fluxo Alternativo|
|-----|-----|
|1. Identificar necessidade de pagamento | A1. Falha na conexão com o servidor de pagamento|
|2. Selecionar método de pagamento | A2. Método de pagamento não aceite|
|3. Realizar o pagamento | A3. Saldo insuficiente|
|4. Confirmar pagamento realizado com sucesso | A4. Falha na confirmação do pagamento|
|5. Receber confirmação do sistema | A5. Falha na confirmação do sistema|

### User stories para UC1.08
Cada história de usuário forma um item de trabalho que tem valor claro para o cliente.

**US1.08a** Como utilizador, pretendo efetuar o pagamento de uma prestação para manutenção residencial, de forma a garantir a continuidade do serviço.  
**US1.08b** Como utilizador, pretendo selecionar o método de pagamento para a prestação, de forma a utilizar a opção mais conveniente para mim, mesmo que este método não seja aceite.  
**US1.08c** Como utilizador, pretendo efetuar o pagamento mesmo que não tenha saldo suficiente, de forma a evitar atrasos no serviço de manutenção.  

### Planeamento do Sprint


|UC | História Utilizador | Fluxos | Estimativa| 5th SB |
|--- | --- | --- | --- | --- |
|1.1 Pagamento de Prestação|1.1a Identificar necessidade de pagamento |FB |1d|x|
|1.1 Pagamento de Prestação|1.1b Selecionar método de pagamento |FB, A2|1d| |
|1.1 Pagamento de Prestação|1.1c Saldo insuficiente |FB, A3|2h|x|

### Testes de Aceitação para US1.08a Identificar necessidade de pagamento

* Tentar identificar a necessidade de pagamento sem conexão com o servidor de pagamento.
* Testar diferentes métodos de pagamento.
* Verificar se o pagamento foi corretamente registado para o utilizador.
* Verificar se o sistema atualizou corretamente o saldo do utilizador.

### Testes de Aceitação para US1.08b Selecionar método de pagamento

* Tentar diferentes métodos de pagamento para garantir a aceitação.
* Verificar se o sistema lida adequadamente com métodos de pagamento não aceites.
* Confirmar se o utilizador pode selecionar com sucesso o método desejado.

### Testes de Aceitação para US1.08c Saldo insuficiente

* Tentar efetuar um pagamento quando o saldo da conta é zero.
* Tentar efetuar um pagamento com um saldo ligeiramente insuficiente.
* Efetuar um pagamento quando o saldo da conta é insuficiente, mas permitindo um pagamento extra.

## Mockups da interface

### Mockup para o US1.08

A próxima figura apresenta o mockup para o caso de uso "Pagamento de prestação". O utilizador consultará a lista de pagamentos através de um browser. A lista de pagamentos irá apresentar a quantidade de pedidos que o cliente tem no momento, podendo estes variar entre os seguintes estados "Concluído", "Em Execução" e "Por Iniciar". Os pedidos que ainda não estão concluídos não têm a opção de pagamento disponível, apresentando-se o botão "Pagamento de prestação" desabilitado.

![UC1 08](https://github.com/RubenCosta96/repo_M01/assets/120483588/8339c312-37f5-432d-8f42-e2ad7e73033d)



## Diagrama de Estado para o Pagamento de Prestação

Um pagamento de uma prestação pode apresentar diferentes estados tendo em conta o diagrama de estado apresentado na figura abaixo. O pagamento pode ser cancelado pelo proprietário como referido no UC1.05. Um pagamento tem a possibilidade de falhar no momento do pagamento, o qual irá atualizar o seu estado para "Falha no pagamento" e automaticamente passar ao estado "Por pagar" por consequência dessa falha, em caso do pagamento ser efetuado com o sucesso o mesmo será dado como concluído.

![DEstado_UC1 08](https://github.com/RubenCosta96/repo_M01/assets/120483588/7d910e58-6ed4-44d1-91fa-30e7d71fc506)


### Narrativa do UC2.03 - Envia Proposta

|   Fluxo Básico   | Fluxo Alternativo     |
|----------|------|
| 1. O prestador de serviços seleciona "Envia Proposta". | A1. Guarda a proposta como rascunho. |
| 2. Preenche os detalhes da proposta, destacando o tipo de serviço. | A2. Edita uma proposta guardada. |
| 3. Anexa documentos relevantes que suportam a proposta. | A3. Anexa documentos adicionais. |
| 4. Revê e confirma o envio da proposta. | A4. Cancela o processo de envio. |

## Histórias do Utilizador para UC2.03
- **US2.3a** Como prestador de serviços, quero enviar uma proposta ao cliente para apresentar as minhas condições sobre o serviço.  
- **US2.3b** Como prestador de serviços, quero ter a opção de guardar uma proposta como rascunho.  
- **US2.3c** Como prestador de serviços, quero editar uma proposta guardada para efetuar atualizações ou correções.  
- **US2.3d** Como prestador de serviços, quero anexar documentos relevantes à minha proposta para oferecer informações adicionais ao cliente.  
- **US2.3e** Como prestador de serviços, quero ter a opção de cancelar o processo de envio da proposta se necessário.  

## Planeamento da Sprint
A tabela a seguir inclui todas as histórias de utilizadores dos casos de uso que foram decompostos anteriormente. BF refere-se ao Fluxo Básico, e A# refere-se aos fluxos alternativos. O 3º Backlog da Sprint (SB) incluirá as UCs marcadas com "X".

| UC   | História do Utilizador    | Fluxos  | Estimativa | 5th SB |
|------|---------------------------|---------|------------|-------|
| 2.03 | 2.3a Envia proposta        | BF      | 3d         | X     |
| 2.03 | 2.3b Guarda como rascunho  | A1, A2  | 2d         | X     |
| 2.03 | 2.3c Edita rascunho        | A2      | 1d         |       |
| 2.03 | 2.3d Anexa documentos      | BF, A3  | 2d         |       |
| 2.03 | 2.3e Cancela envio         | A4      | 4h         |       |

### Testes de Aceitação para US2.3a Envia proposta (Envia Proposta)
- Preencher o formulário de proposta e submetê-lo.
- Verificar que a proposta submetida está associada ao prestador de serviços correto.
- Confirmar que os detalhes da proposta estão corretos.
- Verificar se os documentos anexados foram carregados com sucesso.
- Garantir que o processo de submissão atualiza a data e hora.

### Testes de Aceitação para US2.3b Salva como rascunho (Envia Proposta)
- Preencher o formulário de proposta e salvá-lo como rascunho.
- Aceder ao rascunho salvo e confirmar que os dados estão retidos.
- Editar o rascunho e verificar se as alterações são refletidas.
- Guardar o rascunho novamente e garantir que a data e hora são atualizados.

## Mockups da interface

### Mockup para o US2.03

A próxima figura apresenta o mockup para o caso de uso "Envio de proposta". O prestador de serviços terá acesso à sua lista de pedidos recebidos, no qual irá selecionar o pedido ao qual deseja enviar a proposta. Na página de envio da proposta o mesmo terá disponível os dados do cliente, os seus dados assim como o tipo de serviço a realizar relativo ao pedido. Nessa mesma página do lado direito o prestador irá preencher a tabela com os "Tipo de Serviço" necessários para a realização do pedido assim como a "Duração prevista", seguida do "Valor(c/IVA)" e finalmente algumas "Observações" necessárias quanto aos tipo de serviços realizados. Tem ainda a possibilidade de adicionar algum tipo de "Observações gerais" no final da tabela em caso de necessidade. Caso esteja como deseja pode então prosseguir para o "Enviar proposta".

![UC2 03](https://github.com/RubenCosta96/repo_M01/assets/120483588/f1d7b48e-5fd8-4b7f-8c4c-7bd0cac52eb8)


## Diagrama de Estado para o Envio da Proposta

Uma nova proposta pode apresentar diferentes estados tendo em conta o diagrama de estado apresentado na figura abaixo. Inicialmente é criada uma nova proposta cujo o seu estado é "Proposta em Preparação", a qual após enviada pelo prestador passa para o estado "Proposta Enviada". A mesma pode ser cancelada pelo prestador de serviços como referido no UC2.03 a qual irá então apresentar o estado "Proposta Cancelada". A proposta caso enviada e vista pelo cliente a mesma passa para "Proposta Por Analisar" até ao mesmo aceitar ou recusar, podendo entao está apresentar o estado "Proposta Aceite" ou "Proposta Não Aceite" dependendo da resposta do cliente, a qual irá ser dada como concluído o processo de envio da proposta.

![DEstado_UC2 03](https://github.com/RubenCosta96/repo_M01/assets/120483588/7ca4876c-3ce1-4886-96ca-4e497915df84)
