
# Sistema de Reserva de Carros Corporativos

**Nome da Estudante:** Larissa Hoffmann de Souza  
**Curso:** Engenharia de Software  
**Data de Entrega:** 24/03/2025  

---

## Resumo

O sistema tem como objetivo otimizar o controle de uso de veículos da frota corporativa. Baseado em uma arquitetura de micro serviços, com React.js no frontend e NestJS no backend, PostgreSQL como banco de dados e infraestrutura em nuvem (Azure), o projeto aborda desde os requisitos funcionais e não funcionais até os aspectos de segurança, usabilidade e monitoramento, propondo uma solução escalável, segura e de alto desempenho.

---

## 1. Introdução

### 1.1. Contexto

Empresas que mantêm uma frota de veículos corporativos enfrentam desafios relacionados à organização de reservas, controle de uso, rastreabilidade e conformidade documental. Processos manuais ou descentralizados tendem a gerar retrabalho, riscos operacionais e baixa eficiência. Este projeto propõe o desenvolvimento de uma aplicação web responsiva para centralizar e automatizar a gestão de reservas de carros, oferecendo controle completo sobre veículos, rotas, documentos e usuários.

### 1.2. Justificativa

No contexto da engenharia de software, este projeto representa uma aplicação prática de diversos conceitos fundamentais da área. Além disso, a solução possui aplicabilidade real, podendo ser adaptada a qualquer organização que precise controlar o uso de veículos de forma digital, segura e escalável. Dessa forma, o projeto possui relevância acadêmica e aplicabilidade prática.

### 1.3. Objetivos

**Objetivo Geral:**  
Desenvolver um sistema web completo de gerenciamento de reservas de veículos corporativos, com controle de acesso baseado em perfis e suporte à auditoria de uso.

**Objetivos Específicos:**

- Definir e implementar requisitos funcionais e não funcionais.
- Aplicar arquitetura de micro serviços com C4 Model.
- Desenvolver interfaces responsivas com React.js, priorizando usabilidade.
- Implementar backend com NestJS e banco de dados PostgreSQL.
- Integrar cache com Redis e autenticação com JWT + OAuth2.
- Automatizar CI/CD com GitHub Actions.
- Monitorar a aplicação com Prometheus e Grafana.
- Garantir segurança com criptografia, controle de sessão e logs de auditoria.
- Disponibilizar o sistema em ambiente em nuvem escalável (Azure).

---

## 2. Descrição do Projeto

### 2.1. Tema do Projeto

O projeto propõe o desenvolvimento de uma plataforma web para gerenciamento de reservas de veículos corporativos, com funcionalidades específicas por tipo de usuário: Administrador, Aprovador e Usuário. A aplicação permitirá o controle completo de solicitações de uso de carros, cadastro de veículos e postos credenciados, emissão de relatórios e preenchimento de checklists de devolução.

### 2.2. Problemas a Resolver

- Ausência de automatização na gestão e controle de reservas veiculares.
- Inexistência de histórico e rastreabilidade de reservas e documentos.
- Dificuldade de padronizar o processo de solicitação e aprovação de uso de carros.
- Falta de relatórios consolidados sobre o uso de veículos.

### 2.3. Limitações

- Integração com órgãos de trânsito para consulta ou emissão de multas em tempo real.
- Módulo de manutenção preventiva ou corretiva dos veículos.
- Suporte a aplicativos móveis nativos (iOS/Android) — a solução será responsiva via navegador.
- Controle financeiro completo com integração a sistemas de reembolso ou folha de pagamento.
- Auditoria jurídica de uso indevido de veículos ou incidentes legais.

---

## 3. Especificação Técnica

### 3.1. Requisitos de Software

#### Requisitos Funcionais (RF)

- **RF01**: O sistema deve permitir ao administrador criar, atualizar e remover usuários.  
- **RF02**: O sistema deve permitir ao administrador atribuir e revogar permissões de aprovador.  
- **RF03**: O sistema deve autenticar os usuários com base em login/senha.  
- **RF04**: O sistema deve permitir que administradores e aprovadores cadastrem novos carros informando placa, modelo, cor e quilometragem.  
- **RF05**: O sistema deve permitir que administradores e aprovadores atualizem os dados dos carros.  
- **RF06**: O sistema deve permitir que administradores e aprovadores removam carros.  
- **RF07**: O sistema deve permitir que administradores e aprovadores cadastrem postos credenciados.  
- **RF08**: O sistema deve permitir que administradores e aprovadores atualizem e removam dos postos cadastrados.  
- **RF09**: O sistema deve permitir que usuários solicitem reservas informando local de saída, chegada, data e horário.  
- **RF10**: O sistema deve permitir que o administrador exclua solicitações de reserva.  
- **RF11**: O sistema deve permitir que aprovadores aprovem ou cancelem reservas pendentes.  
- **RF12**: O sistema deve permitir que usuários façam upload de documentos após o uso do carro (CNH, recibo de posto, foto da quilometragem, outros gastos).  
- **RF13**: O sistema deve permitir que administradores e aprovadores consultem e validem os documentos enviados.  
- **RF14**: O sistema deve permitir que administradores cadastrem, atualizem e removam modelos de checklist.  
- **RF15**: O sistema deve permitir que usuários preencham o checklist ao devolver o carro.  
- **RF16**: O sistema deve permitir que os aprovadores preencham um checklist de validação na devolução do carro.  
- **RF17**: O sistema deve permitir a geração de relatórios filtráveis por: Usuário; Carro; Filial; Período.  
- **RF18**: O sistema deve permitir que usuários visualizem seu histórico pessoal de uso de veículos.  
- **RF19**: O sistema deve permitir ao usuário visualizar os postos cadastrados no caminho entre origem e destino da reserva.

#### Requisitos Não-Funcionais (RNF)

- **RNF01**: O sistema deve ser acessível via navegador web responsivo.  
- **RNF02**: A autenticação dos usuários deve ser realizada de forma segura, utilizando JWT e OAuth2.  
- **RNF03**: O backend deve ser implementado utilizando o framework NestJS.  
- **RNF04**: O frontend deve ser desenvolvido com React.js.  
- **RNF05**: O sistema deve utilizar banco de dados relacional PostgreSQL para persistência de dados.  
- **RNF06**: O sistema deve utilizar Redis como mecanismo de cache.  
- **RNF07**: A aplicação deve seguir arquitetura baseada em micro serviços.  
- **RNF08**: O sistema deve manter logs de auditoria com rastreabilidade de ações por usuário.  
- **RNF09**: A interface do usuário deve ser intuitiva, seguindo boas práticas de UX/UI.  
- **RNF10**: A aplicação deve possuir tempo médio de resposta inferior a 2 segundos para operações comuns.  
- **RNF11**: O sistema deve seguir o padrão arquitetural MVC.  
- **RNF12**: O sistema deve garantir alta disponibilidade.

### 3.1.1. Funcionalidades Futuras

- **RF20 (Futuro)**: Sugestão de rota entre origem e destino com API do Google Maps.  
- **RF21 (Futuro)**: Vincular multas a usuários com base na reserva ativa.  
- **RF22 (Futuro)**: Integração com Active Directory (AD).  
- **RF23 (Futuro)**: Integração com Microsoft Teams e Outlook.
---

### 3.2. Considerações de Design

O design do sistema foi orientado por princípios de modularidade, escalabilidade, manutenibilidade e segurança. Os protótipos de interface do usuário serão desenvolvidos no **Figma**, permitindo validação da experiência antes da implementação com React.js.

**Visão Inicial da Arquitetura:**

- Frontend: React.js  
- Backend: NestJS  
- Banco de Dados: PostgreSQL  
- Cache: Redis  
- Integrações: OAuth2  
- Infraestrutura: Docker + Azure

**Padrões Adotados:**

- Microserviços  
- MVC  
- RESTful API  
- Autenticação com JWT + OAuth2

**Modelos C4:**

- Diagrama de Contexto 
 
![structurizr-SystemContext-001](https://github.com/user-attachments/assets/d7b9e5c8-ed3c-4553-9c2e-08ea14fea74c)

- Diagrama de Contêineres  

![structurizr-Container-001-002](https://github.com/user-attachments/assets/aef542e4-ba0a-4800-9e92-a27e4335a6d9)

- Diagrama de Componentes  

![structurizr-Component-001](https://github.com/user-attachments/assets/e91d9850-8dbb-4dea-9ae9-9accde697945)

---

### 3.3. Stack Tecnológica

#### Linguagens

- TypeScript  
- SQL (PostgreSQL)

#### Frontend

- React.js  
- Tailwind CSS  
- Axios  
- React Router

#### Backend

- NestJS  
- TypeORM ou Prisma  
- Passport.js + JWT  
- Class Validator  
- Swagger

#### Ferramentas

- Git + GitHub  
- GitHub Actions  
- **Figma** (protótipos)  
- Prometheus + Grafana  
- Wiki (documentação)  
- GitHub Projects

#### Execução

- Docker  
- Azure

---

### 3.4. Considerações de Segurança

- **Autenticação e Autorização**: JWT + OAuth2 + RBAC  
- **Proteção contra Ataques**: SQLi, XSS, CSRF, via ORM seguro e headers  
- **Upload Seguro**: Validação de tipo, extensão e tamanho  
- **Logs e Auditoria**: Winston + OpenTelemetry  
- **Sessões**: Expiração automática + controle no Redis  
- **Deploy em Nuvem**: Azure com segurança reforçada

---

## 4. Próximos Passos

### **Portfólio I**

- Modelagem de interfaces e fluxos no Figma.  
- Definição do banco de dados no PostgreSQL.  
- Setup de ambiente com Docker.  
- Estruturação do repositório e CI/CD.  
- Implementação inicial do backend (NestJS) e autenticação.  
- Primeiras telas do frontend (React.js).  
- Defesa do Portfólio I.  
- Elaboração do plano de produto.

### **Portfólio II**

- Implementação completa das funcionalidades.  
- Integração entre frontend e backend.  
- Upload de documentos e geração de relatórios.  
- Otimização de performance e sessões com Redis.  
- Testes automatizados (unit, integração, e2e).  
- Deploy com monitoramento.  
- Documentação técnica e manual do usuário.  
- Apresentação final e defesa.

---

## 5. Referências


- [ATLASSIAN. Jira Software](https://www.atlassian.com/software/jira)  
- [C4 MODEL. Structurizr](https://c4model.com/)  
- [DOCKER. Docker Documentation](https://docs.docker.com/)  
- [FACEBOOK. React](https://reactjs.org/)  
- [FIGMA. Figma Design Tool](https://www.figma.com/)  
- [FOWLER, Martin. MVC – Model View Controller](https://martinfowler.com/eaaDev/uiArchs.html)  
- FOWLER, Martin. *Patterns of Enterprise Application Architecture*. Addison-Wesley, 2002.  
- [GITHUB. GitHub Actions Documentation](https://docs.github.com/en/actions)  
- [GITHUB PROJECTS](https://github.com/features/project-management/)  
- [GRAFANA. Grafana Labs](https://grafana.com/)  
- [JWT.IO. JSON Web Tokens](https://jwt.io/introduction)  
- [MICROSOFT. Azure Documentation](https://learn.microsoft.com/en-us/azure/)  
- [NESTJS. NestJS Framework](https://nestjs.com/)  
- [OAUTH. OAuth 2.0 Framework](https://oauth.net/2/)  
- [OPENTELEMETRY. OpenTelemetry](https://opentelemetry.io/)  
- [POSTGRESQL. PostgreSQL](https://www.postgresql.org/)  
- [PROMETHEUS. Prometheus](https://prometheus.io/)  
- [REDIS. Redis.io](https://redis.io/)  
- [WINSTON. Logger para Node.js](https://github.com/winstonjs/winston)

---

## 6. Apêndices (Opcionais)

Dados adicionais que possam ser relevantes.

---

## 7. Avaliações de Professores

- Considerações Professor/a: ____________________________________________  
- Considerações Professor/a: ____________________________________________  
- Considerações Professor/a: ____________________________________________


