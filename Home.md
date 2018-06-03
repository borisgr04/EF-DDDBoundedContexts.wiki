Welcome to the EF-DDDBoundedContexts wiki!

1. Activar Migraciones:
PM> enable-migrations 
More than one context type was found in the assembly 'EF-DDDBoundedContexts'.
**To enable migrations for 'EF_DDDBoundedContexts.CompanyContext', use Enable-Migrations -ContextTypeName EF_DDDBoundedContexts.CompanyContext.**
To enable migrations for 'EF_DDDBoundedContexts.EnviosContext', use Enable-Migrations -ContextTypeName EF_DDDBoundedContexts.EnviosContext.
To enable migrations for 'EF_DDDBoundedContexts.RecurosHumanosContext', use Enable-Migrations -ContextTypeName EF_DDDBoundedContexts.RecurosHumanosContext.

2. Debe seleccionar la migración solo para para el Contexto Completo
Enable-Migrations -ContextTypeName EF_DDDBoundedContexts.CompanyContext


3. Agregar otro contexto que acceda a otra base de datos
??
Enable-Migrations -ContextTypeName EF_DDDBoundedContexts.SeguridadContext –MigrationDirectory:SeguridadContextMigrations 
Add-migration –configuration Console.App.EmployeeContextMigrations.Configuration "migration name" 

