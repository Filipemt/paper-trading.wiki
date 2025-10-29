### 1. Introdução

#### 1.1 Propósito
Este documento descreve a estratégia, o plano e os casos de teste para a validação da API RESTful da plataforma de Paper Trading v1.0. O objetivo é garantir que a aplicação atenda aos requisitos funcionais e não-funcionais especificados no SRS e opere de forma confiável e segura.

#### 1.2 Escopo
O escopo deste documento cobre o teste do backend (API RESTful) incluindo testes de unidade, testes de integração da camada web e testes manuais de ponta a ponta (E2E). O teste de performance e testes de segurança aprofundados (penetration testing) estão fora do escopo da v1.0.

#### 1.3 Acrônimos e Abreviações
(Mesmos do SRS, SDD, SAD)
- **E2E:** End-to-End (Ponta a Ponta)

#### 1.4 Referências
- SRS - Software Requirements Specification: Paper Trading API v1.0  
- SDD - Software Design Description: Paper Trading API v1.0  
- SAD - Software Architecture Document: Paper Trading API v1.0  

---

### 2. Estratégia de Testes

#### 2.1 Abordagem Geral
Adotaremos uma abordagem de **Pirâmide de Testes**, priorizando testes de unidade rápidos e isolados, complementados por testes de integração da camada web e finalizados com testes manuais E2E para validação do fluxo completo.

#### 2.2 Níveis de Teste

- **Testes de Unidade:**
  - **Foco:** Validar a lógica de negócio dentro das classes de Serviço (`*Service`) e componentes críticos (ex: `CPFValidator`, `JwtTokenProviderAdapter`) em isolamento.  
  - **Ferramentas:** JUnit 5, Mockito (para mockar dependências como `Repository Ports`, `PriceProvider`).  
  - **Cobertura Esperada:** Alta. Deve cobrir os principais caminhos de sucesso e de falha (lançamento de exceções) da lógica de negócio.

- **Testes de Integração da Camada Web:**
  - **Foco:** Validar o contrato da API (endpoints, DTOs, status HTTP, tratamento de exceções) e a integração entre `Controller`, `GlobalExceptionHandler` e a camada de serviço (mockada).  
  - **Ferramentas:** Spring Boot Test (`@WebMvcTest`), MockMvc, JUnit 5, Mockito (`@MockBean` para mockar `UseCases`).  
  - **Cobertura Esperada:** Média. Deve cobrir os principais fluxos de sucesso e erro para cada endpoint.

- **Testes Manuais E2E:**
  - **Foco:** Validar o fluxo completo da aplicação, desde a requisição HTTP até a persistência no banco de dados e a resposta final. Simular a experiência do usuário.  
  - **Ferramentas:** Postman, Banco de Dados H2 (via DBeaver ou H2 Console).  
  - **Cobertura Esperada:** Baixa (focada nos "smoke tests" e validação visual). Serve como validação final e para explorar cenários não cobertos pelos testes automatizados.

#### 2.3 Tipos de Teste

- **Testes Funcionais:** Verificar se cada caso de uso (UC-01 a UC-09) funciona conforme especificado no SRS.  
- **Testes de Validação:** Verificar se as validações de entrada (`@Valid`, `@CPF`, etc.) funcionam corretamente, rejeitando dados inválidos com status `400`.  
- **Testes de Tratamento de Erro:** Verificar se as exceções de negócio (`*NotFoundException`, `InsufficientFundsException`, etc.) e de segurança (`AuthenticationException`) são tratadas corretamente pelo `GlobalExceptionHandler`, retornando os status HTTP e mensagens apropriadas (`404`, `400`, `401`, `409`).  
- **Testes de Segurança (Básicos):** Verificar se endpoints protegidos retornam `401` sem token e `2xx` com token válido. Verificar se um usuário não consegue acessar dados de outro (implícito nos testes que usam `SecurityContextHolder` ou `findByPortfolio`).

---

### 3. Ambiente de Teste

- **Testes Automatizados (Unidade e Integração):** Executados via Maven (`mvn test`) ou pela IDE. Utilizam o contexto de teste do Spring Boot, com mocks (Mockito) e, para alguns testes de integração (não planejados em detalhe aqui, mas possíveis), um banco de dados H2 em memória. O perfil Spring `test` pode ser usado para configurações específicas, se necessário.  
- **Testes Manuais E2E:** Executados manualmente pelo desenvolvedor usando Postman contra a aplicação rodando localmente com o perfil `dev` (H2 em modo arquivo para persistência entre reinicializações).

---

### 4. Funcionalidades a serem testadas

| UC (SRS) | Funcionalidade | Cenários Principais a Testar (Sucesso e Falha) | Nível(is) de Teste Prioritário |
|-----------|----------------|-----------------------------------------------|--------------------------------|
| UC-01 | Registro de Usuário | Registro bem-sucedido; E-mail duplicado; CPF duplicado; CPF inválido; Dados de entrada inválidos (`@NotBlank`, `@Size`). | Unidade (Service), Integração (Web) |
| UC-02 | Autenticação (Login) | Login bem-sucedido; E-mail não encontrado; Senha incorreta. | Unidade (Service), Integração (Web) |
| UC-03/04 | Listar/Buscar Ativos | Listagem paginada; Busca por ticker existente; Busca por ticker inexistente. | Unidade (Service), Integração (Web) |
| UC-05 | Consultar Carteira | Carteira vazia; Carteira com posições; Cálculo correto dos totais. | Unidade (Service), Integração (Web) |
| UC-06 | Criar Ordem (`MARKET`) | Compra bem-sucedida (nova posição); Compra bem-sucedida (atualiza posição); Saldo insuficiente; Venda bem-sucedida; Posição insuficiente. | **Unidade (Service)**, Integração (Web) |
| UC-06 | Criar Ordem (`LIMIT`) | Compra/Venda bem-sucedida (status `PENDING`); Validação de saldo/posição falha. | Unidade (Service), Integração (Web) |
| UC-07 | Listar Ordens | Listagem paginada; Filtro por status (ex: `PENDING`). | Unidade (Service), Integração (Web) |
| UC-08 | Listar Transações | Listagem paginada e ordenada. | Unidade (Service), Integração (Web) |
| UC-09 | Cancelar Ordem Pendente | Cancelamento bem-sucedido; Ordem não encontrada; Ordem não pertence ao usuário; Ordem não está `PENDING`. | Unidade (Service), Integração (Web) |
| N/A | Segurança (Autenticação JWT) | Acesso a endpoint protegido sem token (`401`); Acesso com token válido (`2xx`); Acesso com token inválido/expirado (`401`/`403` via EntryPoint). | Integração (Web), Manual (Postman) |
| N/A | Validação de Entrada | Requisição com JSON malformado; Requisição com campos faltando (`@NotNull`); Requisição com campos inválidos (`@Email`, `@CPF`, etc.). | Integração (Web) |

---

### 5. Casos de Teste (Exemplos de Alto Nível)

- **Teste Unitário - `OrderService.createOrder` (Saldo Insuficiente):**
  - **Dado:** Um usuário com saldo de R$ 100.  
  - **Quando:** Tenta criar uma ordem de compra `MARKET` no valor de R$ 200.  
  - **Então:** O serviço deve lançar `InsufficientFundsException`.

- **Teste de Integração Web - `AuthController.register` (Email Duplicado):**
  - **Dado:** O `RegisterUserUseCase` mockado está configurado para lançar `UserAlreadyExistsException`.  
  - **Quando:** Uma requisição `POST /api/v1/auth/register` é enviada com dados válidos.  
  - **Então:** A resposta HTTP deve ser `409 Conflict` com a mensagem de erro padronizada.

- **Teste Manual E2E - Fluxo de Compra:**
  - **Dado:** Usuário logado via Postman (token obtido).  
  - **Quando:** Envia `POST /api/v1/orders` para comprar 10 PETR4 (MARKET).  
  - **Então:**  
    - Resposta é `201 Created` com os detalhes da ordem/transação.  
    - Verifica no banco (H2): `Order` e `Transaction` criadas, `Portfolio.balance` debitado, `Position` criada/atualizada corretamente (quantidade e preço médio).  

> **Nota:** Casos de teste detalhados seriam documentados separadamente ou diretamente no código dos testes automatizados.

---

### 6. Critérios de Entrada e Saída (Simplificado)

- **Critério de Entrada:** Código da funcionalidade implementado e build passando.  
- **Critério de Saída (v1.0):** Testes automatizados para os fluxos críticos implementados e passando. Testes manuais E2E para os principais fluxos realizados com sucesso. *(Cobertura completa de testes automatizados é um objetivo para pós-v1.0.)*
"""