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

### Planeamento da Sprint
A tabela seguinte inclui todas as histórias de utilizador dos casos de uso que foram anteriormente decompostos. FB representa o Fluxo Básico e A# representa os fluxos alternativos. O Backlog da 3ª Sprint (SB) incluirá os UCS marcados com um "X".

| UC    | História de Utilizador | Fluxos | Estimativa | 5th SB |
|-------|------------------------|--------|------------|--------|
| 2.06 Emite Fatura |2.06a Geração da Fatura | FB | 3d | x |
| 2.06 Emite Fatura |2.06b Revisão e Validação da Fatura | A1, A2 | 4d | x |
| 2.06 Emite Fatura |2.06c Emissão da Fatura | A3 | 2d |  |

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


## Mockups da interface

As maquetes de interface ajudam a compreender melhor as funcionalidades a serem criadas.

### Mockups para o UC2.06

A próxima figura apresenta a maquete para o caso de uso "Emitir fatura". O utilizador acederá ao sistema de pedidos de serviços através da web.

![MockUp UC2.06](https://github.com/RubenCosta96/repo_M01/assets/120483588/4b270363-5eff-47d7-b72f-be7bfbfae0da)
