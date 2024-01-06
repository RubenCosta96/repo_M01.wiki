<div align="justify">

# Planeamento Inicial do Projeto

## Arquitetura Técnica
Os vários componentes funcionais têm requisitos técnicos diferentes. Neste projeto os componentes “Pedidos de Serviço” e “Painel do Prestador de Serviços” necessitam de estar operacionais através de uma plataforma web. Para esse acesso será criado um “web server” utilizando a plataforma apache, o mesmo necessita de utilizar o protocolo “HTTPS” para que seja assegurada a segurança da ligação.</br>
É também necessário criar um servidor de base de dados, para o efeito será utilizado a plataforma MYSQL.</br>
Estas escolha foram realizadas de forma que a plataforma “HomeCare Solutions” seja intuitiva, segura e rápida tendo em conta o custo benefício das diversas plataformas disponíveis. 

![Desenhofunc](https://github.com/RubenCosta96/repo_M01/assets/120483584/3af5ec27-0350-4d06-99fe-d988bc4de55c)

## Preparação do Product Backlog (PB)

Neste projeto, o backlog do produto é composto por Casos de Uso (UC) e Fatias de Caso de Uso (UCS), em vez de utilizar Histórias de Utilizador.
A priorização de CdU consiste na atribuição de um nível de prioridade a cada item do “Product backlog”, sendo de seguida os mesmos organizados por nível de prioridade, de forma que os itens de maior prioridade seja desenvolvidos primeiro. Para essa organização foi utilizada a técnica MoScoW, a mesma utiliza 4 tipos de prioridades: Deve ter (“Must-Have”), Deveria ter (“Should-Have”), Poderia ter (“Could-Have”), Teria/ Não Teria(“Would/Won't”).

|   UC Code   | UC Name     |   Priority  |
|----------|------| ----------- |
| UC1.01   | Pedir Serviço|     Must        |
| UC1.03   | Aceitar Proposta|      Must       |
| UC1.04   | Cancelar Pedido|      Must       |
| UC1.07   | Listar Pagamentos|      Must       |
| UC1.08   | Pagamento Prestação|       Must      |
| UC2.01   | Aceitar Pedido |  Must   |
| UC2.02   | Envia proposta |     Must        |
| UC2.03   | Carregar Fatura | Must  |
| UC2.05   | Carregar recibo |      Must       |
| UC3.01   | Atualizar software |      Must       |
| UC3.04   | Restaurar senhas |      Must       |
| UC1.05   | Listar Pedidos | Should  |
| UC1.02   | Alterar Pedido|     Should        |
| UC1.06   | Ver Lista de Pedidos |       Should      |
| UC3.03   | Listar utilizadores|      Should       |
| UC1.06   | Ver Estado do Serviço|      Could       |
| UC3.02   | Verificar estatísticas |      Could       |
| UC3.05   | Desativar contas |  Would   |




## Plano do projeto (roadmap)

Este projeto irá ser lançado em 5 sprints, tendo uma duração prevista de, aproximadamente, 9 meses.

Data           | Lançamento  | Funcionalidades                                | Numero_Sprint
---------------|-------------|------------------------------------------------|----------
10 de Março    | Versão 1    | Registo de utilizadores, Solicitação de Serviços básicos | 06
15 de Maio     | Versão 2    | Gestão de Perfis de Utilizadores, Adição de Serviços Avançados | 09
20 de Julho    | Versão 3    | Sistema de Pagamentos Integrado, Melhorias na Interface | 12
25 de Setembro | Versão 4    | Avaliações e Comentários, Sistema de Agendamento Avançado | 15
30 de Novembro | Versão 5    | Relatórios Detalhados, Chat para Comunicação Direta | 18



## Diagrama de Classes

![Diagrama de Classes](https://github.com/RubenCosta96/repo_M01/assets/120483588/ed131502-be6c-4126-ad3d-7a95b35b232c)