# Planeamento e desenvolvimento de sprint

Durante o planeamento do sprint, os casos de uso de maior prioridade são detalhados através do desenvolvimento de narrativas. Para preparar o próximo sprint, as UC são divididas em histórias de utilizadores. Para cada caso de uso, o conjunto de histórias de utilizador deve completar o comportamento completo do caso de uso. Este documento também apresenta os artefactos de design de projeto desenvolvidos para apoiar o desenvolvimento de software. Considerando a UC de alta prioridade na tabela de priorização, foi selecionada a UC do listar pagamento (UC1.08) e emite fatura (UC2.06).

## Listar Pagamento (UC1.08)


### Narrativa do UC1.08

|   Fluxo Básico   | Fluxo Alternativo     |
|----------|------|
| 1 Selecionar opção "Listar Pagamentos"  | A1. Seleciona uma pagamento especifico |
| 2 Mostra lista pagamentos   | A2. Mostra detalhes do pagamento selecionado  |

### User stories para UC1.08
Cada História de Utilizador forma um item de trabalho que tem um valor claro para o administrador

**US1.08a**  Como propriedade, pretendo listar todos os pagamentos associados à minha conta (efetuados e a efetuar).  
**US1.08b**  Como propriedade, quero aceder às contas dos utilizadores para resolver problemas de acesso.

### Planeamento da Sprint
A tabela seguinte inclui todas as histórias de utilizador dos casos de uso que foram anteriormente decompostos. FB representa o Fluxo Básico e A# representa os fluxos alternativos. O Backlog da 3ª Sprint (SB) incluirá os UCS marcados com um "X".

### Testes de Aceitação para US1.08a Visualizar todos os pagamentos

-   Verificar se a lista de pagamentos está atualizada e correta.
-   Testar listar pagamentos quando não existe nenhum pagamento associado à conta do proprietário.
-   Verificar se os pagamentos estão corretamente categorizados (efetuados e a efetuar).

### Testes de Aceitação para US1.08b Detalhes adicionais de um pagamento

-   Selecionar um pagamento específico e verificar se os detalhes estão corretamente.
-   Tentar selecionar um pagamento inexistente e verificar se o sistema lida corretamente com a situação.

## Emite Fatura (UC2.06)

### Narrativa do UC2.06

| Fluxo Básico | Fluxo Alternativo |
| ------------- | ----------------- |
| 1. Prestador de serviços gera a fatura | A1. Erro ao gerar a fatura |
| 2. Fatura é revista | A2. Fatura é cancelada |
| 3. Fatura é emitida para o cliente |  |

### User stories para UC2.06
Cada História de Utilizador forma um item de trabalho que tem um valor claro para o prestador de serviços.

**US2.06a** Como prestador de serviços, quero gerar uma fatura para registar o serviço realizado.  
**US2.06b** Como prestador de serviços, quero rever e validar a fatura antes de enviá-la ao cliente.  
**US2.06c** Como prestador de serviços, quero emitir a fatura para o cliente assim que for validada.  


### Testes de Aceitação para US2.06a Geração da Fatura

- Garantir que o prestador de serviços pode inserir todas as informações necessárias na fatura.
- Verificar se o sistema gera automaticamente detalhes padrão e valores corretos.
- Testar diferentes formatos e tipos de faturas para garantir compatibilidade.

### Testes de Aceitação para US2.06b Revisão e Validação da Fatura

- Simular erros durante a geração da fatura e verificar se o sistema os trata corretamente.
- Garantir que a revisão e validação são passos distintos e realizados de forma adequada.
- Verificar se a fatura é marcada como "validada" após o processo de revisão.

### Testes de Aceitação para US2.06c Emissão da Fatura

- Emitir uma fatura e verificar se o sistema realiza todas as ações necessárias.
- Testar diferentes cenários de emissão para garantir consistência.

## Planeamento da Sprint
A tabela seguinte inclui todas as histórias de utilizador dos casos de uso que foram anteriormente decompostos. FB representa o Fluxo Básico e A# representa os fluxos alternativos. O Backlog da 3ª Sprint (SB) incluirá os UCS marcados com um "X".

| UC    | História de Utilizador | Fluxos | Estimativa | 5th SB |
|-------|------------------------|--------|------------|--------|
| 1.08 Listar Pagamento |1.08a Autenticação do Administrador | FB  | 3d | x |
| 1.08 Listar Pagamento |1.08b Acesso às Contas de Utilizadores | FB  | 2d | x |
| 2.06 Emite Fatura |2.06a Geração da Fatura | FB | 3d | x |
| 2.06 Emite Fatura |2.06b Revisão e Validação da Fatura | A1, A2 | 4d | x |
| 2.06 Emite Fatura |2.06c Emissão da Fatura | A3 | 2d |  |

## Mockups da interface

As maquetes de interface ajudam a compreender melhor as funcionalidades a serem criadas.

### Mockup para o UC1.08

A próxima figura apresenta a maquete para o caso de uso "Listar Pagamento". O utilizador acederá ao sistema de pedidos de serviços através da web.

![Mockup](https://github.com/RubenCosta96/repo_M01/assets/120483584/31dbd70e-14c4-4640-985a-644a94e019ab)

### Mockup para o UC2.06

A próxima figura apresenta a maquete para o caso de uso "Emitir fatura". O utilizador acederá ao sistema de pedidos de serviços através da web.

![MockUp UC2.06](https://github.com/RubenCosta96/repo_M01/assets/120483588/4b270363-5eff-47d7-b72f-be7bfbfae0da)

## Diagrama de Sequência

### Emite Fatura - (UC2.06)

![Diagrama Seq UC2.06](https://github.com/RubenCosta96/repo_M01/assets/120483588/5ef2f8a9-0268-49c6-af05-c0a46a6e10eb)

## Diagrama de classes

![Diagrama Classes S07](https://github.com/RubenCosta96/repo_M01/assets/120483588/2ccfb678-5c2a-426f-91bc-4678be9ece22)
