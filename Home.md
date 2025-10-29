Bem-vindo à documentação técnica da **Paper Trading API**, uma plataforma RESTful projetada para simular operações de compra e venda de ativos financeiros, permitindo que usuários pratiquem trading sem riscos financeiros reais.  

Este Wiki reúne todos os documentos de engenharia de software que descrevem a **arquitetura**, **design**, **requisitos** e **estratégia de testes** do sistema, conforme boas práticas do ciclo de desenvolvimento de software.

---

## 📘 Documentos Técnicos

| Sigla | Documento | Descrição |
| :---- | :--------- | :--------- |
| **SRS** | [Software Requirements Specification](https://github.com/Filipemt/paper-trading/wiki/SRS-%E2%80%90-Software-Requirements-Specification:-Paper-Trading-API) | Descreve os requisitos funcionais e não funcionais da API, casos de uso e regras de negócio. |
| **SDD** | [Software Design Description](https://github.com/Filipemt/paper-trading/wiki/SDD-%E2%80%90-Software-Design-Description) | Detalha o design de software, diagramas de classes, fluxos e a implementação lógica dos requisitos do SRS. |
| **SAD** | [Software Architecture Document](https://github.com/Filipemt/paper-trading/wiki/SAD-%E2%80%90-Software-Architecture-Document) | Apresenta a visão arquitetural da API, seus padrões de design, camadas e decisões arquiteturais. |
| **STD** | [Software Test Document](https://github.com/Filipemt/paper-trading/wiki/STD-%E2%80%90-Software-Test-Document) | Define a estratégia, tipos e níveis de teste aplicados na API, com exemplos de casos de teste. |

---

## ⚙️ Stack Tecnológica

- **Linguagem:** Java 17+  
- **Framework:** Spring Boot 3+  
- **Banco de Dados:** PostgreSQL (produção) / H2 (desenvolvimento e testes)  
- **ORM:** Spring Data JPA (Hibernate)  
- **Migrations:** Flyway  
- **Segurança:** Spring Security com JWT  
- **Testes:** JUnit 5, Mockito, MockMvc  
- **Build:** Maven  

---

## 🧱 Estrutura da Arquitetura (Resumo)

O projeto segue o estilo **Arquitetura Hexagonal (Ports & Adapters)**, dividida em três camadas principais:

- **Domínio:** Lógica de negócio e entidades centrais.  
- **Aplicação:** Casos de uso e orquestração de regras.  
- **Infraestrutura:** Controllers REST, persistência (JPA), segurança e integração externa.

---

## 🚀 Versão Atual

- **Versão:** v1.0  
- **Status:** Estável (MVP)  
- **Próximos Passos:**  
  - Implementar roles e permissões (USER/ADMIN).  
  - Adicionar integração com API de preços externa.  
  - Aumentar cobertura de testes automatizados.  
