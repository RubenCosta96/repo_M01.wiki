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

### Mockups para o UC1.03

A próxima figura apresenta a maquete para o caso de uso "Aceita Proposta". O utilizador acederá ao sistema de pedidos de serviços através da web.

![image](https://github.com/RubenCosta96/repo_M01/assets/120483588/6d6d197a-bb64-44be-961c-cd271e5a252a)

### Mockup para o US2.03

A próxima figura apresenta o mockup para o caso de uso "Envio de proposta". O prestador de serviços terá acesso à sua lista de pedidos recebidos, no qual irá selecionar o pedido ao qual deseja enviar a proposta. Na página de envio da proposta o mesmo terá disponível os dados do cliente, os seus dados assim como o tipo de serviço a realizar relativo ao pedido. Nessa mesma página do lado direito o prestador irá preencher a tabela com os "Tipo de Serviço" necessários para a realização do pedido assim como a "Duração prevista", seguida do "Valor(c/IVA)" e finalmente algumas "Observações" necessárias quanto aos tipo de serviços realizados. Tem ainda a possibilidade de adicionar algum tipo de "Observações gerais" no final da tabela em caso de necessidade. Caso esteja como deseja pode então prosseguir para o "Enviar proposta".

![UC2 03](https://github.com/RubenCosta96/repo_M01/assets/120483588/f1d7b48e-5fd8-4b7f-8c4c-7bd0cac52eb8)


## Diagrama de sequência

### Envia Proposta - (UC1.03)

![UC1 03](https://github.com/RubenCosta96/repo_M01/assets/120483588/7feb95b8-45e0-4a88-8d80-3ce774f77f8f)
