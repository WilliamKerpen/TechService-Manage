# TechService Manager (TSM)

**English** | [Português](#português-br)

---

# 🇺🇸 English

## Overview

TechService Manager is a responsive web application designed to manage service orders, customers, devices, technicians, and replacement parts for technical assistance businesses.

The application aims to improve operational efficiency, inventory control, task management, and service tracking.

## Project Objectives

- Centralize customer and device information.
- Manage service orders throughout their lifecycle.
- Assign technicians, deadlines, and priorities.
- Monitor service order progress.
- Automate inventory deductions.
- Provide operational and financial indicators.
- Ensure secure access through role-based permissions.
- Provide a responsive interface for mobile devices.

## Initial Scope

### Authentication and Authorization

- User authentication.
- Administrator and technician roles.
- Role-based access control.
- Secure password storage.

### Customer Management

- Register customers.
- View customer information.
- Update customer records.
- Manage customer records.

### Device Management

- Register customer devices.
- Associate devices with customers.
- Manage device information and service history.

### Service Order Management

- Create and manage service orders.
- Register reported defects and estimated costs.
- Assign responsible technicians.
- Define deadlines and priorities.
- Upload device photos.
- Track service order status.

### Service Order Workflow

1. Received
2. Under Analysis
3. Awaiting Approval
4. Under Repair
5. Ready
6. Delivered

### Inventory Management

- Register replacement parts.
- Monitor available quantities.
- Define minimum stock levels.
- Automatically deduct parts assigned to service orders.
- Prevent negative inventory.

### Dashboard

- Open service orders.
- Monthly revenue.
- Low-stock alerts.
- Service orders by status.

## Technology Stack

| Component | Technology |
|-----------|------------|
| Backend | Java / Spring Boot |
| Frontend | Thymeleaf / Bootstrap |
| Database | PostgreSQL |
| ORM | Spring Data JPA / Hibernate |
| Security | Spring Security |
| Build Tool | Maven |
| Testing | JUnit / Mockito |
| Code Quality | Checkstyle |
| CI | GitHub Actions |
| Deployment | Docker / Docker Compose |
| Version Control | Git / GitHub |

## Development Methodology

The project follows the Kanban agile methodology.

Development activities are managed using GitHub Projects and organized into three workflow stages:

- Todo
- In Progress
- Done

A Work in Progress (WIP) limit of one active task is adopted to improve focus and reduce unfinished work.

GitHub Issues are used to document requirements, acceptance criteria, priorities, and development tasks.

Milestones are used to organize incremental deliveries.

## Version Control Strategy

The project follows GitHub Flow.

- The main branch represents the stable version.
- Each development task is implemented in a separate branch.
- Branch names reference their corresponding issues.
- Commits follow the Conventional Commits standard.
- Changes are integrated through Pull Requests.
- Automated quality checks will be performed through GitHub Actions.

## Planned Project Structure

```text
TechService-Manage/
├── .github/
│   └── workflows/
├── docs/
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   └── test/
│       └── java/
├── .gitignore
├── pom.xml
└── README.md
```

## Planned Milestones

- v0.1 - Planning and Modeling
- v0.2 - Core Infrastructure
- v0.3 - Core Features
- v0.4 - Quality and Improvements
- v1.0 - Production Release

## Installation and Execution

The application is currently in the planning stage.

Installation requirements, environment variables, database configuration, and execution instructions will be documented during development.

## Quality Assurance

The project will use automated tests to validate business rules and application behavior.

Continuous integration will be implemented using GitHub Actions to execute tests and code quality checks.

## Scope Change Management

Changes to the initial project scope will be documented through GitHub Issues, project board updates, commits, and revisions to this README.

## Project Status

🚧 Planning and modeling in progress.

## Author

William Kerpen

## Academic Context

This project is being developed as part of the Software Engineering course at UniFECAF.

The project applies agile methodologies, software modeling, version control, automated testing, continuous integration, and change management to a realistic software solution.

---

# 🇧🇷 Português (BR)

## Visão Geral

O TechService Manager é uma aplicação web responsiva desenvolvida para gerenciar ordens de serviço, clientes, dispositivos, técnicos e peças de reposição de empresas de assistência técnica.

A aplicação tem como objetivo melhorar a eficiência operacional, o controle de estoque, o gerenciamento de tarefas e o acompanhamento dos serviços realizados.

## Objetivos do Projeto

- Centralizar as informações de clientes e dispositivos.
- Gerenciar ordens de serviço durante todo o seu ciclo de vida.
- Atribuir técnicos responsáveis, prazos e prioridades.
- Monitorar o andamento das ordens de serviço.
- Automatizar a baixa de peças no estoque.
- Disponibilizar indicadores operacionais e financeiros.
- Garantir acesso seguro por meio de permissões baseadas em funções.
- Oferecer uma interface responsiva para dispositivos móveis.

## Escopo Inicial

### Autenticação e Autorização

- Autenticação de usuários.
- Perfis de administrador e técnico.
- Controle de acesso baseado em funções.
- Armazenamento seguro de senhas.

### Gerenciamento de Clientes

- Cadastrar clientes.
- Consultar informações dos clientes.
- Atualizar dados cadastrais.
- Gerenciar registros de clientes.

### Gerenciamento de Dispositivos

- Cadastrar dispositivos dos clientes.
- Associar dispositivos aos respectivos clientes.
- Gerenciar informações e histórico de manutenção dos dispositivos.

### Gerenciamento de Ordens de Serviço

- Criar e gerenciar ordens de serviço.
- Registrar defeitos relatados e custos estimados.
- Atribuir técnicos responsáveis.
- Definir prazos e prioridades.
- Enviar fotografias dos dispositivos.
- Acompanhar o status das ordens de serviço.

### Fluxo das Ordens de Serviço

1. Recebido
2. Em Análise
3. Aguardando Aprovação
4. Em Reparo
5. Pronto
6. Entregue

### Gerenciamento de Estoque

- Cadastrar peças de reposição.
- Monitorar quantidades disponíveis.
- Definir níveis mínimos de estoque.
- Realizar automaticamente a baixa das peças utilizadas nas ordens de serviço.
- Impedir que o estoque apresente quantidades negativas.

### Painel de Indicadores (Dashboard)

- Ordens de serviço em aberto.
- Faturamento mensal.
- Alertas de estoque baixo.
- Ordens de serviço agrupadas por status.

## Tecnologias Utilizadas

| Componente | Tecnologia |
|------------|------------|
| Backend | Java / Spring Boot |
| Frontend | Thymeleaf / Bootstrap |
| Banco de Dados | PostgreSQL |
| ORM | Spring Data JPA / Hibernate |
| Segurança | Spring Security |
| Gerenciamento de Build | Maven |
| Testes | JUnit / Mockito |
| Qualidade de Código | Checkstyle |
| Integração Contínua | GitHub Actions |
| 