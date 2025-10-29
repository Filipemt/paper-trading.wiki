## **SDD - Software Design Description: 

### 1. Introdução

#### 1.1 Propósito

Este documento fornece uma descrição detalhada do design da API RESTful da plataforma de Paper Trading. Ele descreve a arquitetura de software, os principais componentes, seus relacionamentos, responsabilidades e os padrões de design utilizados, servindo como guia técnico para o desenvolvimento e manutenção do sistema.  
Ele complementa o SRS (Software Requirements Specification):  
[Software Requirements Specification](https://www.notion.so/Software-Requirements-Specification-29bf89849bfc80b1972df1453eca8792?pvs=21)

#### 1.2 Escopo

O escopo abrange o design do backend da API, detalhando as camadas de **Domínio**, **Aplicação** e **Infraestrutura**, bem como os aspectos de persistência, segurança, comunicação com APIs externas (planejado) e a interface da API RESTful.  
A **v1.0** refere-se ao estado implementado, enquanto a **v2.0** detalha os aprimoramentos e funcionalidades futuras planejadas.

#### 1.3 Acrônimos e Abreviações

- **API:** Application Programming Interface  
- **RESTful:** Representational State Transfer  
- **JWT:** JSON Web Token  
- **DTO:** Data Transfer Object  
- **JPA:** Jakarta Persistence API  
- **CRUD:** Create, Read, Update, Delete  
- **UC:** Use Case (Caso de Uso)  
- **RN:** Regra de Negócio  
- **Ativo:** Instrumento financeiro negociável (ex: Ação PETR4)  
- **Portfólio:** Representação da carteira de investimentos virtual de um usuário  
- **Posição:** Quantidade e preço médio de um ativo específico detido por um portfólio  
- **Ordem:** Intenção de comprar ou vender um ativo  
- **Transação:** Registro histórico de uma ordem executada  
- **Ordem a Mercado (Market):** Ordem para executar imediatamente ao melhor preço disponível  
- **Ordem Limitada (Limit):** Ordem para executar apenas a um preço específico ou melhor  
- **IoC:** Inversion of Control  
- **DI:** Dependency Injection  
- **ORM:** Object-Relational Mapping  
- **CQS:** Command Query Separation (implícito no design UseCase)

#### 1.4 Referências

- SRS - Software Requirements Specification: Paper Trading API

---

### 2. Arquitetura do Sistema

#### 2.1 Visão Arquitetural

A API adota a **Arquitetura Hexagonal (Portas e Adaptadores)**.  
O objetivo central é isolar o núcleo da lógica de negócio (**Domínio e Aplicação**) das dependências externas e detalhes de implementação (**Infraestrutura**).  
Isso promove alta testabilidade, manutenibilidade e flexibilidade tecnológica.

#### 2.2 Camadas da Arquitetura

O sistema é logicamente dividido em três camadas principais:

- **Camada de Domínio (`domain`):**
  - Contém as entidades de negócio (`@Entity`), value objects (Enums), exceções de negócio customizadas e interfaces dos repositórios (`Ports`).
  - Livre de dependências externas, exceto JPA para anotações.

- **Camada de Aplicação (`application`):**
  - Orquestra os casos de uso (interfaces `UseCase`).
  - Contém serviços (`@Service`) que implementam os UseCases, coordenando a lógica de negócio e transações.

- **Camada de Infraestrutura (`infrastructure`):**
  - Implementa adaptadores de persistência, web (controllers, DTOs), segurança (JWT, filtros), provedores externos (ex: preços) e configurações.

#### 2.3 Regra de Dependência

As dependências fluem **somente para dentro**:


#### 2.4 Tecnologia Utilizada (Stack Principal)

- **Linguagem:** Java 17+  
- **Framework:** Spring Boot 3+  
- **Persistência:** Spring Data JPA (Hibernate), Flyway, H2 (Dev), PostgreSQL (Prod - Planejado)  
- **Segurança:** Spring Security, JWT (`auth0/java-jwt`)  
- **API:** Spring Web (MVC), Jackson (JSON)  
- **Documentação:** Springdoc OpenAPI (Swagger UI)  
- **Testes:** JUnit 5, Mockito, Spring Boot Test  
- **Build:** Maven  
- **Utilitários:** Lombok  

---

### 3. Design Detalhado

#### 3.1 Camada de Domínio (`domain`)

- **Entidades:** `User`, `Portfolio`, `Asset`, `Position`, `Order`, `Transaction`
  - Uso de `@Entity` e Lombok (`@Getter`, `@Setter`, `@Builder`).
  - `User` implementa `UserDetails` para integração com Spring Security.

- **Relacionamentos:**  
  - `@OneToOne`, `@ManyToOne`, `@OneToMany` com `FetchType.LAZY`.  
  - `cascade` usado criteriosamente.

- **Repositórios (Ports):**  
  - Interfaces `RepositoryPort` definem os contratos de persistência para a camada de aplicação.

- **Serviços (Ports):**  
  - Contratos para provedores externos (`TokenProviderPort`, `PriceProviderPort`).

- **Exceções:**  
  - Exceções customizadas (`NotFoundException`, `InsufficientFundsException`, etc.) que representam falhas de regras de negócio.

#### 3.2 Camada de Aplicação (`application`)

- **Use Cases (Interfaces):**  
  - Interfaces como `RegisterUserUseCase`, `CreateOrderUseCase`, `ViewPortfolioUseCase`.

- **Serviços (Implementações):**  
  - Classes `@Service` (`AuthService`, `OrderService`) que implementam os UseCases.

- **Transações:**  
  - Métodos anotados com `@Transactional` garantem atomicidade.

#### 3.3 Camada de Infraestrutura (`infrastructure`)

- **Persistência:**
  - Repositórios `JpaRepository` e adaptadores que implementam as `RepositoryPort`.
  - Flyway para versionamento do schema.

- **Web:**
  - **Controllers:** `@RestController`, `@RequestMapping`, `ResponseEntity`, DTOs imutáveis.
  - **Validação:** Bean Validation + Validadores customizados.
  - **Exceções:** `GlobalExceptionHandler` com respostas JSON padronizadas.

- **Segurança:**
  - **JWT:** `JwtTokenProviderAdapter`, `JwtAuthenticationFilter`, `SecurityConfig`, `AuthorizationService`.
  - **Senhas:** Hasheadas com `BCryptPasswordEncoder`.

- **Provedor de Preços:**
  - `SimulatedPriceProviderAdapter` (v1.0).
  - `PriceProviderAdapter` com API externa (v2.0).

---

### 4. Design de Dados

- **Modelo Relacional:**  
  - Gerado pelo Flyway.  
  - Tipos adequados (`BIGINT`, `VARCHAR`, `DECIMAL`, `TIMESTAMP`, etc.).

- **Chaves e Constraints:**  
  - `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE` (email, cpf, ticker, etc.).

- **Versionamento:**  
  - Histórico de migrações armazenado em `flyway_schema_history`.

---

### 5. Design de Segurança

- **Autenticação:**  
  - JWT Bearer (`Authorization: Bearer <token>`).

- **Autorização:**  
  - v1.0: Apenas autenticação.  
  - v2.0: Autorização por Roles (`USER`, `ADMIN`).

- **Gerenciamento de Segredos:**  
  - Variáveis de ambiente (JWT secret, credenciais DB).

- **Proteções:**  
  - CSRF desabilitado (stateless).  
  - Headers de segurança (ajustados para H2 em dev).

---

### 6. Design da API

- **Padrão:** RESTful  
- **Formato:** JSON  
- **Endpoints:** `/api/v1/auth`, `/assets`, `/portfolios`, `/orders`, `/transactions`  
- **Verbos:** `POST`, `GET`, `DELETE`  
- **Paginação:** `Pageable`  
- **Erros:** `ErrorResponseDTO` padronizado  
- **Documentação:** Swagger UI (`/swagger-ui.html`)

---

### 7. Decisões de Design e Trade-offs

- **Arquitetura Hexagonal:**  
  + Testável e desacoplada  
  − Setup inicial mais complexo  

- **JPA/Hibernate:**  
  + ORM consolidado  
  − Requer atenção a performance (`FetchType.LAZY`)

- **Flyway:**  
  + Controle total do schema  
  − Exige disciplina de versionamento  

- **JWT:**  
  + Ideal para APIs stateless  
  − Requer gestão segura de chaves  

- **Validação Customizada:**  
  + Garante integridade  
  − Aumenta complexidade inicial  

- **Testes Automatizados:**  
  + Facilitam refatorações  
  − Demandam tempo adicional  

- **Features Adiadas (v2.0):**  
  Execução de ordens LIMIT, Soft Delete, Roles, Admin UI, Preços Reais — priorização da entrega do core funcional.


