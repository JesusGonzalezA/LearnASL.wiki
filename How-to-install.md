# Backend

## Requirements
* [.NET 5.0](https://dotnet.microsoft.com/en-us/download).
* [Entity Framework Core tools](https://docs.microsoft.com/en-us/ef/core/cli/dotnet).
* Save the videos from [WLASL repository](https://github.com/dxli94/WLASL) in a new directory called static/WLASL2000.
* SQL Server or similar. You can use a docker image like. Read this [article](https://docs.microsoft.com/en-us/azure/azure-sql-edge/disconnected-deployment)

## Configure env variables
I use [this file](https://github.com/JesusGonzalezA/LearnASL/blob/main/backend/Api/appsettings.json) to set the variables that could be public, as they don't contain any password or field that could compromise the security of the application. To store the rest of variables, I use the [Secret Manager tool by Microsoft](https://docs.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-6.0&tabs=linux#enable-secret-storage). 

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
   "TokenOptions": {
      "SecurityKey": "<random-security-key>"
   },
   "PasswordOptions": {
      "SaltSize": 16,
      "KeySize": 32,
      "Iterations": 10000
   },
   "EmailOptions": {
      "UserName": "<your-email-client-username>",
      "Port": "<your-email-client-port>",
      "Password": "<your-email-client-password>"
   },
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

dotnet ef database update -s ../Api
```

### Populate the database
There is a table, called "Dataset". This is used to create the questions from the tests. You can fill it with data from the dataset used to verify the signs made by the users (WLASL dataset). In order to do it, you can install the data from [this gist](https://gist.githubusercontent.com/JesusGonzalezA/1ceb5d3e3a4344bbcfa11e3e2d24fff6/raw/5d4435762b5f49a618bf3946350f4a8f0fc06f80/dataset.csv).

> :wave: Help
>
> If you use Azure Data Studio, you can do it [this way](https://docs.microsoft.com/en-us/sql/integration-services/import-export-data/import-and-export-data-with-the-sql-server-import-and-export-wizard?view=sql-server-ver15).

# Frontend
## Installation
```bash
cd frontend
npm install
```

# AI Module
## Configuration
Go to aiservice/.env file and set your secrets.
```text
SECRET_KEY=<your-secret-key-is-equals-to-your-backend-secret-key>
UPLOAD_FOLDER='./upload'

NUM_CLASSES_EASY = 300
NUM_CLASSES_MEDIUM = 1000
NUM_CLASSES_HARD = 2000
FILE_MODEL_EASY = './model/archived/asl300/FINAL_nslt_300_iters=2997_top1=56.14_top5=79.94_top10=86.98.pt'
FILE_MODEL_MEDIUM = './model/archived/asl1000/FINAL_nslt_1000_iters=5104_top1=47.33_top5=76.44_top10=84.33.pt'
FILE_MODEL_HARD = './model/archived/asl2000/FINAL_nslt_2000_iters=5104_top1=32.48_top5=57.31_top10=66.31.pt'
FILE_PREPROCESS = './model/preprocess/wlasl_class_list.txt'
DEVICE = 'cpu'
MIN_H = 226
MIN_W = 226
MIN   = 226
MAX_H = 256
MAX_W = 256
PROB  = 0.5
NUM_CHANNELS = 3
```
