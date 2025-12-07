# 💇‍♀️ Cabeleireira Salão — Sistema de Agendamento e Controle de Materiais

Sistema para gestão de salão de beleza voltado para cabeleireiras.  
Inclui módulos de **agendamento**, **cadastro de clientes**, **cadastro de serviços** e **controle de materiais utilizados** por atendimento.

---

## 🎯 Objetivo
Facilitar o gerenciamento de agenda e insumos utilizados no salão, permitindo:
- Controle de clientes
- Agenda organizada
- Registro de serviços
- Gestão de estoque de materiais
- Relacionamento entre serviços executados e consumo de materiais

---

## 🗄️ Estrutura do Banco de Dados

O banco de dados está descrito em:  
`database.sql`

Tabelas principais:
- **clientes**
- **servicos_cabeleireira**
- **agendamentos**
- **materiais**
- **materiais_usados**

---

## 🏗️ Modelo Relacional

Relacionamentos:
- 1 cliente → N agendamentos
- 1 serviço → N agendamentos
- 1 agendamento → N materiais usados

---

## 🚀 Tecnologias Recomendadas
- Banco: PostgreSQL
- Backend: Node.js / Python / Java
- Mobile: Flutter ou React Native
- ORM: Prisma / Sequelize / TypeORM

---

## 📦 Importando o banco

```bash
psql -U usuario -d banco < database.sql
