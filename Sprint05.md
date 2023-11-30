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



|   UC    |  Historia Utilizador     |   Fluxos  |  Estimativa  |  5th SB  |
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

## mockups da interface

As maquetes de interface ajudam a compreender melhor as funcionalidades a serem criadas.

### mockups para o UC1.01

A próxima figura apresenta a maquete para o caso de uso "Pedir Serviço". O utilizador acederá ao sistema de pedidos de serviços através da web.


## Diagrama de estado para o pedido

O pedido pode ter estados diferentes de acordo com o diagrama seguinte. Um pedido aberto pode ser cancelado de acordo com as US1.1c e US1.1d. O pedido apenas é valido apos a sua verificação, caso seja validado o mesmo passa a ser valido, caso contrario é cancelado.



Narrativa do UC2.03 - Envia Proposta

Fluxo Básico:                                                           Fluxos Alternativos:     

1. O prestador de serviços seleciona "Envia Proposta".                  A1. Guarda a proposta como rascunho.
2. Preenche os detalhes da proposta, destacando o tipo de serviço.      A2. Edita uma proposta guardada.
3. Anexa documentos relevantes que suportam a proposta.                 A3. Anexa documentos adicionais.
4. Revê e confirma o envio da proposta.                                 A4. Cancela o processo de envio.

Histórias do Utilizador para UC2.03
US2.3a Como prestador de serviços, quero enviar uma proposta ao cliente para apresentar as minhas condições sobre o serviço.

US2.3b Como prestador de serviços, quero ter a opção de guardar uma proposta como rascunho.

US2.3c Como prestador de serviços, quero editar uma proposta guarada para efetuar atualizações ou correções.

US2.3d Como prestador de serviços, quero anexar documentos relevantes à minha proposta para oferecer informações adicionais ao cliente.

US2.3e Como prestador de serviços, quero ter a opção de cancelar o processo de envio da proposta se necessário.

Planeamento da Sprint
A tabela a seguir inclui todas as histórias de utilizadores dos casos de uso que foram decompostos anteriormente. BF refere-se ao Fluxo Básico, e A# refere-se aos fluxos alternativos. O 3º Backlog da Sprint (SB) incluirá as UCs marcadas com "X".

UC	História do Utilizador	     Fluxos     Estimativa     3º SB
2.03	2.3a Envia proposta	     BF	        3d	       X
2.03	2.3b Guarda como rascunho    A1, A2	2d	       X
2.03	2.3c Edita rascunho	     A2	        1d	
2.03	2.3d Anexa documentos	     BF, A3	2d	
2.03	2.3e Cancela envio	     A4	        4h	

Testes de Aceitação para US2.3a Envia proposta (Envia Proposta)
1. Preencher o formulário de proposta e submetê-lo.
2. Verificar que a proposta submetida está associada ao prestador de serviços correto.
3. Confirmar que os detalhes da proposta estão corretos.
4. Verificar se os documentos anexados foram carregados com sucesso.
5. Garantir que o processo de submissão atualiza a data e hora.

Testes de Aceitação para US2.3b Salva como rascunho (Envia Proposta)
1. Preencher o formulário de proposta e salvá-lo como rascunho.
2. Aceder ao rascunho salvo e confirmar que os dados estão retidos.
3. Editar o rascunho e verificar se as alterações são refletidas.
4. Guardar o rascunho novamente e garantir que a data e hora são atualizados.