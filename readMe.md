# API Design – GraphQL Schema

This section contains the **GraphQL schema** for the project.  
All types, queries, mutations, and subscriptions are defined in the [`schema.graphql`](./schema.graphql) file.

## File Structure

- `schema.graphql` → Defines the API contract for the system.

## 🧩 Key Points

- **Company / User / Employee**: Main entities and their relationships.
- **Template / TemplateTask / Task**: Template and task management for onboarding & offboarding processes.
- **Enums**: Standardize roles, process types, and task statuses.
- **Mutations**: Actions like adding a new employee, creating a template, generating tasks, and completing tasks.
- **Subscriptions**: Real-time notifications (e.g., `taskUpdated`, `taskOverdue`).

## 🔗 Usage

You can review the schema in this file:  
👉 [`schema.graphql`](./schema.graphql)

This schema creates a single contract between client and server.  
Developers can use this file to easily build API queries and mutations.
