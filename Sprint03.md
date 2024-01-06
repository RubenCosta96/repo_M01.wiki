# Definição de Requisitos

<div align="justify">

## Modelo de caso de uso

As próximas secções incluem os diagramas de casos de uso e uma breve descrição de cada componente do sistema.
Os diagramas de caso de uso têm como objetivo ilustrar as ações que são desempenhados pelos atores envolvidos no sistema.

### Caso de uso Pedidos de Serviço(UC1.#)

O diagrama seguinte apresenta o caso de uso para a componente de “Pedidos de Serviço”.

![PedidosServicos](https://github.com/RubenCosta96/repo_M01/assets/120483584/8646c367-0856-4db9-8b50-531c09812430)

Os casos de uso "Listar Pagamentos" e "Pagamento prestação" deverão ser implementados por um servidor de pagamentos externo. De seguida, uma breve descrição dos casos de uso a serem implementados.

**UC1.01 – Pedir Serviço** – O proprietário pede um serviço.

**UC1.02 – Alterar Pedido** – O proprietário pode alterar o pedido de um serviço.

**UC1.03 – Aceitar Proposta** – O proprietário verifica a proposta recebida e aceita a mesma.

**UC1.04 – Recusar Proposta** – O proprietário verifica a proposta recebida e recusa a mesma.

**UC1.05 – Cancelar Pedido** – O proprietário pode cancelar um pedido de serviço.

**UC1.06 – Ver Lista de Pedidos** – O proprietário pode listar todos os pedidos efetuados.

**UC1.07 – Ver Estado do Serviço** – O proprietário pode ver o estado do seu serviço.

**UC1.08 – Listar Pagamentos** – O proprietário pode listar todos os pagamentos efetuados e a efetuar.

**UC1.09 – Pagamento Prestação** – O proprietário faz o pagamento de uma prestação do serviço contratado.

### Caso de uso Painel de Prestador de Serviços(UC2.#)

O diagrama seguinte apresenta o caso de uso para a componente de “Painel de Prestador de Serviços”.

![PainelPrestadorServicos](https://github.com/RubenCosta96/repo_M01/assets/120483584/a1bbc947-8b7c-4aed-a54b-8d811b0ba43e)

O caso de uso "Receção de pagamento" deve ser implementado por um servidor de pagamentos externo. De seguida, uma breve descrição dos casos de uso a serem implementados.

**UC2.01 - Analise Pedido** - O prestador de serviços analisa o pedido do proprietário.

**UC2.02 - Recusa Pedido** - O prestador de serviços recusa o pedido do proprietário.

**UC2.03 - Envia proposta** - O prestador de serviços aceita o pedido do proprietário e envia proposta.

**UC2.04 - Envia contraproposta** - O prestador de serviços reformula a sua proposta e envia como contraproposta.

**UC2.05 - Presta serviço** - O prestador de serviços efetua a prestação do serviço.

**UC2.06 - Emite fatura** - O prestador de serviços emite a fatura relativa ao serviço realizado.

**UC2.07 - Emite recibo** - O prestador de serviços emite o recibo relativo ao pagamento efetuado pelo proprietário.

### Caso de uso Painel de administrador(UC3.#)

O diagrama seguinte apresenta o caso de uso para a componente de “Painel de Administração”.

![Admin](https://github.com/RubenCosta96/repo_M01/assets/120483584/3edc1a9d-acb5-4735-901e-a6efe01c84b7)

De seguida, uma breve descrição dos casos de uso a serem implementados.

**UC3.01 – Resolução de conflitos** – O Administrador resolve qualquer falha dentro do software.

**UC3.02 – Gestão de contas** – O Administrador gere as contas resolvendo qualquer tipo de problema por parte dos utilizadores do software, tais como acessos, alteração de dados, etc.

**UC3.03 – Manutenção do software** – O Administrador faz a manutenção regular do software, mantendo a sua fiabilidade, rapidez e segurança.

**UC3.04 – Listar utilizadores** – O Administrador pode listar os utilizadores.


# Requisitos técnicos

Nesta secção vão estar definidas as regras de negócio, requisitos não funcionais e outras restrições. Inclui também requisitos explícitos que a equipa devera implementar no projeto.

# Regras de negocio

As Regras de Negócio desempenham um papel fundamental na tomada de decisões no âmbito empresarial. Estas regras podem evoluir ao longo do tempo e afetar não apenas casos de uso específicos, mas também outras áreas do negócio. Portanto, é crucial reconhecê-las e acompanhar o seu desenvolvimento.

* **RN01 — Comunicação em Tempo Real** — A plataforma deve permitir a troca de mensagens entre proprietários e prestadores de serviço, de forma a permitir uma comunicação eficaz.
  
* **RN02 — Seleção prestador de serviço** — Quando é realizado um pedido por parte de um proprietário este, devera passar por uma seleção de modo a ser encaminhado a um prestador de serviços da área requisitada.
  
* **RN03 — Registo de Proprietários** — Os proprietários devem registar-se na plataforma para aceder aos serviços.
  
* **RN04 — Pagamento Online**  — Devem ser assegurados aos proprietários pagamentos online de forma segura.
  
* **RN05 — Resolução de Disputas** — Os administradores devem resolver disputas entre proprietários e prestadores de serviços.
  

# Requisitos não funcionais

A maioria dos requisitos não funcionais (RNF) estão implícitos nas regras de negocio.

* **RNF01 — Plataforma Web** — Os "pedidos de serviço" devem funcionar numa plataforma Web.
  
* **RNF02 — Desempenho**— A plataforma deve ser rápida e proporcionar uma boa experiência ao utilizador.
  
* **RNF03 — Compatibilidade dos browsers** — O sistema deve ser compatível com a versão atual ou superior dos navegadores Safari, Chrome e Firefox etc.
  
* **RNF04 — Segurança** — A plataforma deve implementar medidas de segurança, como criptografia para proteger os dados do utilizador e a integridade das transações.
  

# Pressupostos e Restrições

Todas as restrições e decisões que tenham impacto relevante no projeto deverão ser explicitamente mencionadas e documentadas:

* **PR01 — Prazo de entrega do projeto** — O projeto deve estar pronto para implantação no início do 2º semestre.
  
* **PR02 — Tecnologia de Código Aberto** — A equipa deverá utilizar tecnologias de código aberto sempre que possível.
  
* **PR03 — Suporte a Idiomas** — A plataforma deve oferecer suporte a diferentes idiomas.