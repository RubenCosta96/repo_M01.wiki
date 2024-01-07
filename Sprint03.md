# Definição de Requisitos

<div align="justify">

## Modelo de caso de uso

As próximas secções incluem os diagramas de casos de uso e uma breve descrição de cada componente do sistema.
Os diagramas de caso de uso têm como objetivo ilustrar as ações que são desempenhados pelos atores envolvidos no sistema.

### Caso de uso Pedidos de Serviço(UC1.#)

O diagrama seguinte apresenta o caso de uso para a componente de “Pedidos de Serviço”.

![PedidosServicos](https://github.com/RubenCosta96/repo_M01/assets/120483584/9aa955bd-9019-420c-af24-2c3e39c8643a)

Os casos de uso "Listar Pagamentos" e "Pagamento prestação" deverão ser implementados por um servidor de pagamentos externo. De seguida, uma breve descrição dos casos de uso a serem implementados.

**UC1.01 – Pedir Serviço** – O proprietário pede um serviço.

**UC1.02 – Alterar Pedido de serviço** – O proprietário pode alterar o pedido de um serviço.  

**UC1.03 – Aceitar Proposta** – O proprietário verifica a proposta recebida e aceita ou recusa a mesma.  

**UC1.04 – Cancelar Pedido** – O proprietário pode cancelar um pedido de serviço.  

**UC1.05 – Ver Lista de Pedidos** – O proprietário pode listar todos os pedidos efetuados.  

**UC1.06 – Ver Estado do Serviço** – O proprietário pode ver o estado do seu serviço.  

**UC1.07 – Listar Pagamentos** – O proprietário pode listar todos os pagamentos efetuados e a efetuar.  

**UC1.08 – Pagamento Prestação** – O proprietário faz o pagamento de uma prestação do serviço contratado.  

### Caso de uso Painel de Prestador de Serviços(UC2.#)

O diagrama seguinte apresenta o caso de uso para a componente de “Painel de Prestador de Serviços”.

![PainelPrestador](https://github.com/RubenCosta96/repo_M01/assets/120483584/3e8e52b9-f765-487a-9ab1-e152a08ced50)

O caso de uso "Receção de pagamento" deve ser implementado por um servidor de pagamentos externo. De seguida, uma breve descrição dos casos de uso a serem implementados.

**UC2.01 - Aceitar Pedido** - O prestador de serviços aceita ou recusa o pedido do proprietário.

**UC2.02 - Envia proposta** - O prestador de serviços aceita o pedido do proprietário e envia proposta.

**UC2.03 - Carregar fatura** - O prestador de serviços carrega a fatura relativa ao serviço realizado.

**UC2.04 – Lista Serviços** - O prestador de serviços lista todos os serviços.

**UC2.05 - Carregar recibo** - O prestador de serviços carrega o recibo relativo ao pagamento efetuado pelo proprietário.

**UC2.06 - Listar Pedidos** - O prestador de serviços lista todos os pedidos.

### Caso de uso Painel de administrador(UC3.#)

O diagrama seguinte apresenta o caso de uso para a componente de “Painel de Administração”.

![admin](https://github.com/RubenCosta96/repo_M01/assets/120483584/d69f786a-0230-49b5-993d-ce642709dfe0)

De seguida, uma breve descrição dos casos de uso a serem implementados.

**UC3.01 - Atualizar software** - O Administrador atualiza o software.

**UC3.02 - Verificar estatísticas** - O Administrador verifica as estatísticas do sistema, serviços mais pedidos, em que altura do ano foram feitos mais pedidos, etc.

**UC3.03 – Listar utilizadores** – O Administrador pode listar os utilizadores.

**UC3.04 - Restaurar senhas** - O Administrador pode restaurar senhas.

**UC3.05 - Desativar contas** - O Administrador pode desativar contas.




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