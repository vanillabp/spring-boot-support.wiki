## Things to learn about before you start:

1. **Workflow modules**<br>
   For each use-case to be implemented, the BPMN and the underlying implementation form a unit called workflow module.
   A workflow module is encapsulated and distinct to other workflow modules. They are used to provide a scope
   for each module to avoid name-clashes (e.g for BPMN Process IDs and BPMN event names) even if the BPMS used
   does not provide a mechanism to support scopes (e.g. multi-tenancy). [Learn more...](Workflow-modules)

