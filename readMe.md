# API Design – GraphQL Schema

This part explains the **GraphQL schema** of the project.  
All types, queries, mutations, and subscriptions are defined in the [`schema.graphql`](./schema.graphql) file.

## File Structure
- `schema.graphql` → The API contract of the system.

## Key Points
- **Company / User / Employee**: Main entities and how they are connected.  
- **Template / TemplateTask / Task**: Template system and task management for onboarding and offboarding.  
- **Enums**: Standard values for roles, process types, and task status.  
- **Mutations**: Actions like creating employees, creating templates, generating tasks, and completing tasks.  
- **Subscriptions**: Real-time updates for task changes (e.g., `taskUpdated`, `taskOverdue`).  

## Usage
You can see the full schema here:  
[`schema.graphql`](./schema.graphql)  

This schema gives one clear contract between client and server.  
Developers can use it to build queries and mutations easily.

---

## GraphQL Schema Notes

1. **Company, User, Employee split**  
   - **Why?** An employee belongs to a user. Login data is in User, job data (department, manager, position) is in Employee.  
   - **Result:** Safer authentication and clean HR data separation.  

2. **Template → TemplateTask → Task**  
   - **Why?** Tasks are generated from templates instead of creating them manually.  
   - **Result:** Reusable flows, standard process, less mistakes.  

3. **Enums (Role, TemplateType, TaskStatus)**  
   - **Why?** Roles, process types, and task status are fixed sets.  
   - **Result:** No hardcoded strings, stronger type safety.  

4. **Mutations (applyTemplate)**  
   - **Why?** When applying a template to an employee, many tasks are created at once. It must be atomic.  
   - **Result:** Data consistency with transactions. Duplicate tasks are prevented with idempotency keys.  

5. **Subscriptions**  
   - **Why?** Task updates must be seen in real time.  
   - **Result:** Frontend gets instant notifications, better user experience.  

---

## Why This Design?

| Decision / Area                    | Why This Way?                                                                 |
| ---------------------------------- | ----------------------------------------------------------------------------- |
| Company, User, Employee split      | User stores login/auth data, Employee stores HR data. Separation adds clarity. |
| Template chain                     | Tasks generated from templates reduce manual errors and save time.            |
| Enum usage                         | Fixed lists for roles, processes, statuses. Better readability and DX.        |
| applyTemplate mutation             | Bulk creation in a transaction ensures safe and atomic operations.            |
| Subscriptions                      | Needed for real-time updates and overdue alerts.                              |

---
