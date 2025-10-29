## 1. Introdução

### 1.1 Propósito

Este documento descreve a arquitetura de software da API RESTful da plataforma de Paper Trading. O objetivo é apresentar as decisões arquiteturais significativas, os padrões de design adotados, os atributos de qualidade priorizados e a justificativa por trás dessas escolhas. Serve como um guia para entender a estrutura geral do sistema e seus princípios de design.

### 1.2 Escopo

O escopo abrange a arquitetura do backend da API, incluindo a organização das camadas, os principais componentes, seus relacionamentos, os padrões de comunicação, a estratégia de segurança, o gerenciamento de dados e as tecnologias selecionadas.

### 1.3 Acrônimos e Abreviações

(Mesmos do SRS e SDD)

- **QA:** Quality Attribute (Atributo de Qualidade)

### 1.4 Referências

- SRS - Software Requirements Specification: Paper Trading API
- SDD - Software Design Description: Paper Trading API

## 2. Visão Geral da Arquitetura

### 2.1 Objetivos Arquiteturais

A arquitetura visa atender aos seguintes objetivos principais (atributos de qualidade):

- **Manutenibilidade:** Facilitar a modificação e a extensão do sistema no futuro com baixo risco de introduzir defeitos.
- **Testabilidade:** Permitir que a lógica de negócio e os componentes individuais sejam testados de forma isolada e automatizada.
- **Desacoplamento:** Isolar o núcleo da lógica de negócio das dependências externas (UI, banco de dados, APIs de terceiros).
- **Escalabilidade (Futura):** Embora a v1.0 não tenha requisitos explícitos de alta escala, a arquitetura deve permitir a evolução futura para suportar mais usuários e funcionalidades.
- **Segurança:** Garantir a autenticação e autorização adequadas para proteger os dados e funcionalidades do sistema.
- **Confiabilidade:** Assegurar que operações críticas (como transações financeiras) sejam atômicas e consistentes.

### 2.2 Estilo Arquitetural Principal

O estilo arquitetural adotado é a **Arquitetura Hexagonal (Portas e Adaptadores)**. Esta escolha visa atender diretamente aos objetivos de desacoplamento, testabilidade e manutenibilidade. O "hexágono" central contém o Domínio e a Aplicação, interagindo com o mundo exterior através de Portas (interfaces) que são implementadas por Adaptadores na camada de Infraestrutura.

### 2.3 Visão Lógica (Camadas)

A aplicação é dividida nas seguintes camadas lógicas:

- **Domínio:** Contém a lógica de negócio central e o modelo de dados (Entidades, Value Objects, Exceções de Negócio, Interfaces de Repositório - Ports).
- **Aplicação:** Orquestra os casos de uso (Use Cases) e gerencia as transações, dependendo das interfaces da camada de Domínio.
- **Infraestrutura:** Lida com preocupações externas como a interface web (API REST), persistência de dados (JPA/Flyway), segurança (Spring Security/JWT), e integração com serviços externos (Price Provider).

### 2.4 Padrões de Design Chave

- **Portas e Adaptadores:** Para desacoplamento.
- **Inversão de Dependência (DI) / Inversão de Controle (IoC):** Gerenciado pelo Spring Framework para injetar dependências através de interfaces (Ports, UseCases).
- **Repository Pattern:** Abstrai o acesso a dados através de interfaces (`Repository Ports`).
- **DTO (Data Transfer Object):** Usado (`record` Java) para definir os contratos da API e evitar o vazamento de entidades de domínio.
- **Builder Pattern (via Lombok):** Para construção legível de entidades/DTOs complexos.
- **Strategy Pattern (implícito/futuro):** Usado para encapsular lógicas de validação (ex: `@CPF`, `@ValidOrderRequest`) e potencialmente para diferentes tipos de ordem.
- **Command Pattern (implícito):** A estrutura `UseCase` com um método (`register`, `createOrder`) se assemelha ao padrão Command para encapsular ações de negócio.

## 3. Visão de Dados

- **Modelo de Persistência:** Relacional, utilizando um banco de dados PostgreSQL (produção) ou H2 (desenvolvimento).
- **Mapeamento Objeto-Relacional (ORM):** Spring Data JPA com Hibernate como provedor. As entidades Java são mapeadas para tabelas relacionais.
- **Gerenciamento de Esquema:** Flyway é utilizado para versionar e aplicar alterações no esquema do banco de dados de forma automatizada e confiável.
- **Estratégia de Acesso a Dados:** Repositórios Spring Data JPA com métodos derivados pelo nome e consultas JPQL (`@Query`) para filtros dinâmicos.
- **Transacionalidade:** Gerenciada pelo Spring (`@Transactional`) nos métodos de serviço da camada de Aplicação que modificam dados, garantindo atomicidade (ACID).
- **Integridade de Dados:** Assegurada por constraints no banco de dados (NOT NULL, UNIQUE, FOREIGN KEY) definidas nas migrações Flyway e validação de entrada na camada da API.

## 4. Visão de Segurança

- **Autenticação:** Baseada em tokens JWT (Stateless). O fluxo de login (`/auth/login`) valida credenciais via `AuthenticationManager` e emite um JWT assinado com chave secreta.
- **Transporte de Token:** O token é enviado pelo cliente no header `Authorization: Bearer <token>`.
- **Validação de Token:** Um `JwtAuthenticationFilter` customizado intercepta requisições, valida o token (assinatura, expiração) e estabelece o contexto de segurança (`SecurityContextHolder`).
- **Autorização:**
    - **v1.0:** Baseada em autenticação (`.anyRequest().authenticated()` para a maioria dos endpoints).
    - **v2.0 (Planejado):** Baseada em Roles (`USER`, `ADMIN`), implementada com regras `.hasRole()` na `SecurityConfig` e roles associadas à entidade `User`.
- **Gerenciamento de Segredos:** Chave secreta JWT e credenciais de banco lidas de variáveis de ambiente em produção.
- **Proteções Adicionais:** CSRF desabilitado (padrão para APIs stateless), uso de HTTPS (assumido para produção).

## 5. Visão de Implantação (Simplificada)

- **Artefato:** A aplicação é empacotada como um arquivo JAR executável via Spring Boot Maven Plugin.
- **Ambientes:** Suporte a múltiplos ambientes (`dev`, `prod`) através de Perfis do Spring e arquivos `application-{profile}.properties`.
- **Banco de Dados:** H2 em memória/arquivo para desenvolvimento, PostgreSQL para produção.
- **Dependências Externas:**
    - **v1.0:** Nenhuma em tempo de execução (exceto o banco de dados).
    - **v2.0 (Planejado):** Dependência de uma API externa para cotações de mercado.

## 6. Atributos de Qualidade (Como a Arquitetura os Atende)

- **Manutenibilidade:** Alta, devido ao desacoplamento das camadas (Hexagonal), responsabilidades bem definidas (SOLID nos Serviços e UseCases), e uso de padrões claros (Repository, DTO). A adição de novas funcionalidades ou a troca de tecnologias de infraestrutura (ex: trocar JPA por outro ORM, trocar provedor JWT) tem impacto minimizado no núcleo do negócio.
- **Testabilidade:** Alta. A Arquitetura Hexagonal e a DI permitem testes de unidade focados na lógica de negócio (mockando Ports) e testes de integração controlados (`@WebMvcTest`, `@DataJpaTest`).
- **Desacoplamento:** Alto. O Domínio é independente, a Aplicação depende apenas de interfaces, e a Infraestrutura contém todas as dependências concretas.
- **Segurança:** Boa. Utiliza padrões de mercado (Spring Security, JWT), protege contra CSRF, gerencia segredos externamente. A autorização baseada em roles (v2.0) aumentará a granularidade.
- **Confiabilidade:** Boa. O uso de `@Transactional` garante a atomicidade das operações críticas. O Flyway garante a consistência do banco. O tratamento centralizado de exceções melhora a robustez.
- **Performance:** Adequada para v1.0. O uso de `FetchType.LAZY`, paginação e a arquitetura em camadas fornecem uma base razoável. Otimizações específicas (caching, projeções JPA, otimização de queries) seriam consideradas se requisitos de performance mais rigorosos surgissem.

## 7. Riscos e Mitigações Arquiteturais

- **Complexidade da Arquitetura Hexagonal:** Para desenvolvedores não familiarizados, a estrutura pode parecer complexa inicialmente. Mitigação: Documentação (como este SAD) e manutenção da consistência nos padrões.
- **Dependência de API Externa (v2.0):** A disponibilidade e os limites da API de preços podem afetar a funcionalidade. Mitigação: Implementar tratamento de erros robusto, timeouts, e potencialmente caching ou um mecanismo de fallback.
- **Performance de Queries JPA:** Queries complexas ou carregamento EAGER não intencional podem degradar a performance. Mitigação: Uso de `FetchType.LAZY` como padrão, análise de planos de execução SQL, e uso de Projeções ou queries nativas se necessário.
- **Segurança JWT:** Exposição da chave secreta, tokens com longa duração. Mitigação: Gerenciamento de segredos via variáveis de ambiente, tempo de expiração curto em produção, considerar mecanismos de refresh token (v2.0+).
"""