#  Planeamento e desenvolvimento de sprint
Durante o planeamento do sprint, os casos de uso de maior prioridade são detalhados através do desenvolvimento de narrativas. Para preparar o próximo sprint, as UC são divididas em histórias de utilizadores. Para cada caso de uso, o conjunto de histórias de utilizador deve completar o comportamento completo do caso de uso. Este documento também apresenta os artefactos de design de projeto desenvolvidos para apoiar o desenvolvimento de software. Considerando a UC de alta prioridade na tabela de priorização, foi selecionada a UC do aceitamento da proposta (UC1.03) e envio da proposta (UC2.03).

## Use Case: Aceita Proposta (UC1.03)

### Narrativa do UC1.03

|   Fluxo Básico   | Fluxo Alternativo     |
|----------|------|
| 1 Proprietário verifica proposta recebida  | A1. Proprietário recusa proposta |
| 2 Proprietário aceita a proposta   | A2. |

### User stories para UC1.03
Cada História de Utilizador forma um item de trabalho que tem um valor claro para o proprietário.

**US1.03a**  Como proprietário, quero verificar a proposta recebida para decidir sobre sua aceitação.
**US1.03b**  Como proprietário, quero recusar uma proposta que não atenda aos requisitos ou expectativas.
**US1.03c**  Como proprietário, quero aceitar uma proposta que atenda aos requisitos e expectativas.

### Planeamento da Sprint
A tabela seguinte inclui todas as histórias de utilizador dos casos de uso que foram anteriormente decompostos. FB representa o Fluxo Básico e A# representa os fluxos alternativos. O Backlog da 3ª Sprint (SB) incluirá os UCS marcados com um "X".

|   UC    |  História de Utilizador     |   Fluxos  |  Estimativa  |  5th SB  |
|----------|------|-------|------|------|
| 1.03 Aceitar Proposta |1.03a Verificação da Proposta | FB  | 2d | x |
| 1.03 Aceitar Proposta |1.03b Recusa da Proposta | A1  | 3d | x |
| 1.03 Aceitar Proposta |1.03c Aceitação da Proposta | A2 | 3d |  |

### Testes de Aceitação para US1.03a Verificação da Proposta

-   Garantir que o proprietário pode visualizar todas as informações relevantes da proposta.
-   Verificar se o sistema apresenta adequadamente os detalhes da proposta.
-   Testar diferentes formatos de propostas para garantir compatibilidade.

### Testes de Aceitação para US1.03b Recusa da Proposta

-   Tentar recusar uma proposta e verificar se o sistema trata a recusa corretamente.
-   Garantir que a recusa é registrada e comunicada de maneira clara.

## Mockups da interface

As maquetes de interface ajudam a compreender melhor as funcionalidades a serem criadas.

### Mockups para o UC1.03

A próxima figura apresenta a maquete para o caso de uso "Aceita Proposta". O utilizador acederá ao sistema de pedidos de serviços através da web.

![image](https://github.com/RubenCosta96/repo_M01/assets/120483588/6d6d197a-bb64-44be-961c-cd271e5a252a)

## Diagrama de sequência para a Aceitação de proposta

![UC1 03](https://github.com/RubenCosta96/repo_M01/assets/120483588/7feb95b8-45e0-4a88-8d80-3ce774f77f8f)

## UC2.03 - Envio de Proposta

### Narrativa do UC2.03

| Fluxo Básico     | Fluxos Alternativos             |
|-------------------|---------------------------------|
| 1. Enviar proposta | A1. Proposta inválida          |


## Propostas de Desenvolvimento para UC2.03

Cada proposta de desenvolvimento representa uma ideia de trabalho valiosa para a equipa.

**US2.03a** Como prestador de serviços, desejo enviar uma proposta para o utilizador, a de modo a apresentar condições do serviço e preços.

**US2.03b** Como prestador de serviços, desejo garantir que a proposta inclua detalhes específicos, como escopo do projeto e prazos de entrega.

**US2.03c** Como prestador de serviços, desejo identificar qualquer informação ausente ou inconsistência na proposta antes de enviá-la ao utilizador.

### Planejamento da Sprint

A tabela abaixo apresenta todas as propostas de desenvolvimento para os casos de uso que foram previamente analisados. O BF representa o Fluxo Básico e A# representa os fluxos alternativos. O 3º Sprint Backlog (SB) incluirá os UCs marcados com "X".

| UC                | Proposta de Desenvolvimento        | Fluxos                           | Estimativa | 5º SB |
|-------------------|-----------------------------------|----------------------------------|------------|-------|
| 2.03 Envio de Proposta | US2.03a Enviar Proposta | BF                               | 6h         | X     |
| 2.03 Envio de Proposta | US2.03b Detalhes Específicos na Proposta | BF                    | 2d         | X      |
| 2.03 Envio de Proposta | US2.03c Verificação de Informações | BF                        | 1d   

### Testes de Aceitação para US2.03a

-   Validar o envio da proposta com diferentes configurações.
-   Confirmar a inclusão correta dos serviços e preços na proposta.

### Testes de Aceitação para US2.03b

-   Garantir que os detalhes específicos, como escopo e prazos, estão presentes.
-   Verificar a consistência das informações na proposta.

## Mockups da interface

As maquetes de interface ajudam a compreender melhor as funcionalidades a serem criadas.

### Mockups para o UC2.03

A próxima figura apresenta a maquete para o caso de uso "Enviar Proposta". O utilizador acederá ao sistema de pedidos de serviços através da web.

![image](https://github.com/RubenCosta96/repo_M01/assets/120483588/7b57e2fc-f1fc-4307-9da7-092b4fa586ea)
