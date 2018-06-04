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

https://www.dotnettricks.com/learn/entityframework/entity-framework-6-code-first-migrations-with-multiple-data-contexts

Habilitar Migrations
enable-migrations -ContextTypeName EF_DDDBoundedContexts.SeguridadContext -MigrationsDirectory:MigrationsSeguridadContext

Agregar Migrations
Add-Migration -configuration EF_DDDBoundedContexts.MigrationsSeguridadContext.Configuration InitialCreate

Update-Database
Update-Database -configuration EF_DDDBoundedContexts.MigrationsSeguridadContext.Configuration -Verbose


***Pendiente
https://msdn.microsoft.com/en-us/magazine/dn802601.aspx



****Si tiene EF Core y EF
Como aplicar migrations para EF
Entityframework\Add-Migration 
EntityFramework\Update-Database

