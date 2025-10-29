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

