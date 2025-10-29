# Documento de Requisitos — Paper Trading API

## 1. Introdução

### 1.1 Propósito

Este documento descreve os requisitos funcionais e não-funcionais para a API RESTful da plataforma de Paper Trading. O objetivo principal do sistema é permitir que usuários simulem operações de compra e venda de ativos financeiros (inicialmente, ações brasileiras) utilizando dinheiro virtual, com base em cotações de mercado.

### 1.2 Escopo

O escopo deste projeto abrange o desenvolvimento do backend (API RESTful) da plataforma. A API será responsável por:

- Gerenciamento de usuários (registro, autenticação).
- Gerenciamento de portfólios virtuais (saldo, posições).
- Exibição de informações de ativos (dados de catálogo e preços de mercado).
- Processamento de ordens de compra e venda (a mercado e limitadas).
- Consulta de histórico de ordens e transações.

A criação de uma interface de usuário (frontend) está fora do escopo deste documento.

### 1.3 Definições, Acrônimos e Abreviações

- **API:** Application Programming Interface  
- **RESTful:** Representational State Transfer  
- **JWT:** JSON Web Token  
- **DTO:** Data Transfer Object  
- **JPA:** Jakarta Persistence API  
- **CRUD:** Create, Read, Update, Delete  
- **UC:** Use Case (Caso de Uso)  
- **RN:** Regra de Negócio  
- **Ativo:** Instrumento financeiro negociável (ex: Ação PETR4).  
- **Portfólio:** Representação da carteira de investimentos virtual de um usuário.  
- **Posição:** Quantidade e preço médio de um ativo específico detido por um portfólio.  
- **Ordem:** Intenção de comprar ou vender um ativo.  
- **Transação:** Registro histórico de uma ordem executada.  
- **Ordem a Mercado (Market):** Ordem para executar imediatamente ao melhor preço disponível.  
- **Ordem Limitada (Limit):** Ordem para executar apenas a um preço específico ou melhor.  

### 1.4 Visão Geral do Documento

Este documento está organizado da seguinte forma:  
A Seção 2 descreve o sistema de forma geral.  
A Seção 3 detalha os requisitos específicos, divididos em funcionais e não-funcionais.

---

## 2. Descrição Geral

### 2.1 Perspectiva do Produto

A **Paper Trading API** é um sistema backend independente.  
Ela fornecerá endpoints RESTful que poderão ser consumidos por diferentes clientes (ex: uma aplicação web) para construir uma experiência completa de simulação de investimentos.  
Ela interagirá com um banco de dados relacional para persistência e com uma API externa para obter cotações de mercado.

### 2.2 Funções do Produto (Resumo)

- **Autenticação e Autorização:** Registro de novos usuários, login seguro via JWT, e controle de acesso.  
- **Gerenciamento de Portfólio:** Criação automática de portfólio no registro, consulta de saldo, posições e valor total.  
- **Informações de Mercado:** Listagem de ativos disponíveis e consulta de preços (simulados na v1.0, reais na v2.0).  
- **Execução de Ordens:** Criação e processamento de ordens de compra e venda (Market e Limit).  
- **Histórico:** Consulta de ordens enviadas e transações executadas.  

### 2.3 Características do Usuário

Os principais usuários desta API são:

- **Desenvolvedores Frontend:** Consumirão a API para construir interfaces de usuário.  
- **Usuários Finais (indiretos):** Interagirão com a plataforma através de um cliente frontend.  
- **Administradores (v2.0):** Gerenciarão o catálogo de ativos e possivelmente outras funcionalidades do sistema.  

### 2.4 Restrições Gerais

- O sistema será desenvolvido em **Java 17+** com o framework **Spring Boot 3+**.  
- A persistência será feita via **JPA/Hibernate** em um banco de dados relacional (**PostgreSQL** em produção, **H2** em desenvolvimento).  
- A segurança será implementada com **Spring Security** e **JWT**.  
- O gerenciamento do esquema do banco será feito via **Flyway**.  
- A API seguirá os princípios **RESTful** e utilizará **JSON** como formato de dados.  

### 2.5 Suposições e Dependências

- Assume-se que os usuários (desenvolvedores frontend) têm conhecimento de APIs REST e JSON.  
- Assume-se que os usuários finais têm um entendimento básico de operações de compra e venda no mercado financeiro.  
- **(v2.0)** O sistema dependerá de uma API externa para cotações de mercado, que pode ter limites de uso e disponibilidade.  

---

## 3. Requisitos Específicos

### 3.1 Requisitos Funcionais (Casos de Uso)

- **UC-01: Registrar Novo Usuário (v1.0 Implementado)**  
    - **Descrição:** Permitir que um usuário anônimo crie uma nova conta.  
    - **Fluxo:** Receber nome, email, senha, CPF; validar dados (formato CPF, unicidade email/CPF); hashear senha; criar `User` e `Portfolio` (com saldo inicial); gerar e retornar token JWT.  
    - **Exceções:** Email/CPF duplicado, CPF inválido, dados inválidos.  

- **UC-02: Autenticar Usuário (v1.0 Implementado)**  
    - **Descrição:** Permitir que um usuário registrado faça login.  
    - **Fluxo:** Receber email, senha; validar credenciais via `AuthenticationManager`; gerar e retornar token JWT.  
    - **Exceções:** Credenciais inválidas (`AuthenticationException`).  

- **UC-03: Listar Ativos Disponíveis (v1.0 Implementado)**  
    - **Descrição:** Permitir que um usuário autenticado veja os ativos disponíveis.  
    - **Fluxo:** Buscar `Assets` do banco (paginado); para cada `Asset`, buscar preço via `PriceProvider`; retornar `Page<AssetResponseDTO>`.  

- **UC-04: Buscar Ativo por Ticker (v1.0 Implementado)**  
    - **Descrição:** Permitir que um usuário autenticado veja detalhes de um ativo.  
    - **Fluxo:** Buscar `Asset` pelo ticker; buscar preço via `PriceProvider`; retornar `AssetResponseDTO`.  
    - **Exceções:** Ativo não encontrado.  

- **UC-05: Consultar Carteira (v1.0 Implementado)**  
    - **Descrição:** Permitir que um usuário autenticado veja seu portfólio.  
    - **Fluxo:** Buscar `Portfolio` e `Positions` do usuário; para cada `Position`, buscar preço via `PriceProvider`; calcular valores totais; retornar `PortfolioResponseDTO`.  
    - **Exceções:** Portfólio não encontrado.  

- **UC-06: Criar Ordem de Compra/Venda (v1.0 Implementado)**  
    - **Descrição:** Permitir que um usuário autenticado envie uma ordem.  
    - **Fluxo:** Receber dados da ordem (DTO); validar ativo; validar portfólio;  
      **SE MARKET:** validar saldo/posição; criar `Order` (EXECUTED); criar `Transaction`; atualizar `Portfolio`/`Position`.  
      **SE LIMIT:** validar saldo/posição; criar `Order` (PENDING).  
      Retornar `CreateOrderResponseDTO`.  
    - **Exceções:** Saldo insuficiente, Posição insuficiente, Ativo/Portfólio não encontrado, Dados inválidos.  

- **UC-07: Listar Ordens do Usuário (v1.0 Implementado)**  
    - **Descrição:** Permitir que um usuário autenticado veja seu histórico de ordens.  
    - **Fluxo:** Buscar `Orders` do portfólio (paginado, com filtros opcionais: status, tipo, data); mapear para `Page<OrderResponseDTO>`; retornar.  

- **UC-08: Listar Transações do Usuário (v1.0 Implementado)**  
    - **Descrição:** Permitir que um usuário autenticado veja seu extrato de transações.  
    - **Fluxo:** Buscar `Transactions` do portfólio (paginado, ordenado por `timestamp DESC`); mapear para `Page<TransactionResponseDTO>`; retornar.  

- **UC-09: Cancelar Ordem Pendente (v1.0 Implementado)**  
    - **Descrição:** Permitir que um usuário autenticado cancele uma ordem `LIMIT` que ainda não foi executada.  
    - **Fluxo:** Receber `orderId`; buscar `Order` (garantindo que pertence ao usuário); verificar se status é `PENDING`; alterar status para `CANCELLED`; salvar.  
    - **Exceções:** Ordem não encontrada, Ordem não pertence ao usuário, Ordem não está pendente.  

- **UC-10: Executar Ordens `LIMIT` (v2.0 Planejado)**  
    - **Descrição:** O sistema deve monitorar os preços de mercado e executar ordens `LIMIT` pendentes quando as condições de preço forem atingidas.  
    - **Fluxo:** Processo agendado busca ordens `PENDING`; busca preço atual; compara; se condição atingida, executa a ordem (muda status, cria `Transaction`, atualiza `Portfolio`/`Position`).  

- **UC-11: Gerenciar Ativos (Admin) (v2.0 Planejado)**  
    - **Descrição:** Permitir que um usuário `ADMIN` crie, visualize, atualize e (logicamente) delete `Assets`.  
    - **Fluxo:** Endpoints CRUD protegidos para `/admin/assets`.  

---

### 3.2 Requisitos Não-Funcionais

- **Segurança:**  
    - Autenticação via JWT Bearer Token.  
    - Senhas armazenadas com hash BCrypt.  
    - CPF armazenado criptografado (Implementação Pendente/v2).  
    - Prevenção contra enumeração de usuário em endpoints de registro/login.  
    - **(v2.0)** Autorização baseada em Roles (`USER`, `ADMIN`).  
    - Comunicação via HTTPS em produção (assumido).  

- **Performance:**  
    - Tempo de resposta da API para leituras < 500ms sob carga normal (objetivo).  
    - Uso de paginação em todas as listagens para evitar sobrecarga.  
    - Uso de `FetchType.LAZY` nos relacionamentos JPA.  

- **Confiabilidade:**  
    - Operações críticas (execução de ordens) devem ser transacionais (`@Transactional`).  
    - Tratamento de exceções centralizado (`GlobalExceptionHandler`) com respostas padronizadas.  
    - Uso de Flyway para garantir a consistência do esquema do banco.  

- **Manutenibilidade:**  
    - Código organizado seguindo a Arquitetura Hexagonal.  
    - Uso de interfaces (`Ports`, `UseCases`) para desacoplamento.  
    - **(Pendente)** Cobertura adequada de testes unitários e de integração.  

- **Usabilidade (API):**  
    - Aderência aos princípios RESTful.  
    - Uso de DTOs claros para requisições e respostas.  
    - Documentação da API via Swagger/OpenAPI.  

---

### 3.3 Requisitos de Interface Externa

- A API exporá endpoints RESTful sobre HTTP(S), consumindo e produzindo JSON.  
- **(v2.0)** A API consumirá uma interface externa (API REST/JSON) para obter cotações de mercado.  

---

### 3.4 Requisitos de Banco de Dados

- Utilização de um banco de dados relacional compatível com JPA/Hibernate.  
- O esquema será gerenciado e versionado pelo Flyway.  
- Garantia de integridade referencial através de chaves estrangeiras.  
- Índices devem ser criados em colunas frequentemente usadas em cláusulas `WHERE` (ex: `ticker`, `email`, `portfolio_id`).  
- **(v2.0)** Implementação de Soft Delete para entidades relevantes.  
