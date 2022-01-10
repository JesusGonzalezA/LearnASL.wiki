# Backend

## Requirements
* [.NET 5.0](https://dotnet.microsoft.com/en-us/download).
* [Entity Framework Core tools](https://docs.microsoft.com/en-us/ef/core/cli/dotnet).
* Save the videos from [WLASL repository](https://github.com/dxli94/WLASL) in a new directory called static/WLASL2000.
* SQL Server or similar. You can use a docker image like. Read this [article](https://docs.microsoft.com/en-us/azure/azure-sql-edge/disconnected-deployment)

## Configure env variables
You can configure all env variables in [this file](https://github.com/JesusGonzalezA/LearnASL/blob/main/backend/Api/appsettings.json). However, this is not the correct way. For non production cases, you can use the [Secret Manager tool by Microsoft](https://docs.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-6.0&tabs=linux#enable-secret-storage). 

### Configuring the Secret Manager tool
> :wave: Help
>
> To get the options for gmail you can read [this](https://support.google.com/mail/answer/7126229?hl=en#zippy=)

> :wave: Help
>
> To get your connection string you can read [this](https://www.connectionstrings.com/sql-server/)

Save this json in a file called secrets.json in backend/Api. Configure the values correctly.
```json
{
   "TokenOptions__SecurityKey": "<random-security-key>",
   "PasswordOptions__SaltSize": 16,
   "PasswordOptions__KeySize": 32,
   "PasswordOptions__Iterations": 10000,
   "EmailOptions__UserName": "<your-email-client-username>",
   "EmailOptions__Port": "<your-email-client-port>",
   "EmailOptions__Password": "<your-email-client-password>",
   "EmailOptions__Host": "<your-email-client-host>",
   "DatabaseConnectionString": "<your-database-connection-string>"
}
```

```bash
cd backend/Api
dotnet user-secrets init
# For Windows users
type .\secrets.json | dotnet user-secrets set

# For mac/linux users
cat ./secrets.json | dotnet user-secrets set
```

## Create the database
```bash
cd backend/Infrastructure
## If you want to use your own migration
dotnet ef migrations add "<your-migration-name>" -s ../Api

dotnet database update -s ../Api
```

### Populate the database
There is a table, called "Dataset". This is used to create the questions from the tests. You can fill it with data from the dataset used to verify the signs made by the users (WLASL dataset). In order to do it, you can install the data from [this gist](https://gist.githubusercontent.com/JesusGonzalezA/1ceb5d3e3a4344bbcfa11e3e2d24fff6/raw/5d4435762b5f49a618bf3946350f4a8f0fc06f80/dataset.csv).

> :wave: Help
>
> If you use Azure Data Studio, you can do it [this way](https://docs.microsoft.com/en-us/sql/integration-services/import-export-data/import-and-export-data-with-the-sql-server-import-and-export-wizard?view=sql-server-ver15).

# Frontend
## Requirements