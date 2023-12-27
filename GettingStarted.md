## Basic Options for Updating

### 1. Install Packages

You need to install the core package [Upgradier.Core](https://www.nuget.org/packages/Upgradier.Core)

For `each` kind of database engine, you need a package that allows update the database, and increment the version.

If some databases are using Sql Server, add the package [Upgradier.DatabaseEngines.SqlServer](https://www.nuget.org/packages/Upgradier.DatabaseEngines.SqlServer)

If some databases are using PostgreSql, add the package [Upgradier.DatabaseEngines.PostgreSql](https://www.nuget.org/packages/Upgradier.DatabaseEngines.PostgreSql)

If some databases are using MySql/MariaDb, add the package [Upgradier.DatabaseEngines.MySql](https://www.nuget.org/packages/Upgradier.DatabaseEngines.MySql)

The batches (files with SQL content) that are executed in each version must be stored somewhere, the FileSystem, Web Resource, Aws or Azure.

If you store the batches in the file system or a web resource, you dont need more packages.

If you store the batches on Aws, you need the package [Upgradier.BatchStrategies.Aws](https://www.nuget.org/packages/Upgradier.BatchStrategies.Aws)

If you store the batches on Azure, you need the package [Upgradier.BatchStrategies.Azure](https://www.nuget.org/packages/Upgradier.BatchStrategies.Azure)

If you need access Sources file from Aws, you need the package [Upgradier.SourceProviders.Aws](https://www.nuget.org/packages/Upgradier.SourceProviders.Aws)

If you need access Sources file from Azure, you need the package [Upgradier.SourceProviders.Azure](https://www.nuget.org/packages/Upgradier.SourceProviders.Azure)

### 2. Instantiate a Builder

The Updater is created through a builder where you add all the options.

```csharp
UpdateBuilder updateBuilder = new UpdateBuilder()
```

#### 2.1 Add Sources To the Builder

Sources are the databases that you are going to update. They are defined in a file in json format and are environmnent dependent*.

If you store the sources in the file system, for example in an internal file `Databases.json`, the contents is an array:

```json
[
  {
    "Name": "Test-001",
    "Provider": "SqlServer",
    "ConnectionString": "Server=.;Initial Catalog=Test-001;Integrated Security=SSPI;TrustServerCertificate=True"
  },
  ...
]
```

> Environment dependence means that if you are in a not null environment, the file name is sufixed with the environment name. For example in Dev environment, the file searched would be `Databases.Dev.json`.

The code we have so far:

```csharp
UpdateBuilder updateBuilder = new UpdateBuilder()
    .WithFileSourceProvider("c:\\my_secret_folder", "Databases.json")
```

You can encrypt the json file and use the EncryptedFileSourceProvider and SymmetricEncryptor (that uses Aes).


```csharp
string symmetricKeyBase64 = "..."; // Legal key size
string symmetricIvBase64 = "..."; // Legal iv size

UpdateBuilder updateBuilder = new UpdateBuilder()
    .WithSymmetricEncryptor(symmetricKeyBase64, symmetricIvBase64)
    .WithEncryptedFileSourceProvider("c:\\my_secret_folder", "Databases.json");
```

If you have the Sources in a web server, you can use the WebSourceProvider, optionally adding a pre send event handler to secure the message:

```csharp
UpdateBuilder updateBuilder = new UpdateBuilder()
    .WithWebSourceProvider("https://my.fileserver.io/files", "Databases.json", requestMessage => requestMessage.Headers.Authorization = new AuthenticationHeaderValue("Bearer", "..."))
```

If the sources file is in Aws:

```csharp
IAmazonS3 awsS3Client = ...

UpdateBuilder updateBuilder = new UpdateBuilder()
    .WithAwsS3SourceProvider(awsS3Client, BucketName, null, "Sources.json");
```

If the sources file is in Azure:

```csharp
BlobContainerClient blobContainerClient = ...

UpdateBuilder updateBuilder = new UpdateBuilder()
    .WithAzureBlobSourceProvider(blobContainerClient, "Sources.json")
```

#### 2.2 Add Batches To the Builder

Batches, are `.sql` files with a number that indicates its version. Inside a batch file we can execute sql instructions.

Batches are stored in a specific way. For example if we store the batches in the file system with a root directory named `d:\my_files` and we have a Dev and Prod environments and MariaDb (MySql) and SqlServer databases, then the structure should be:

```yml
my_files
  MySql
    Dev
      1.sql
      2.sql
      ...
    Prod
      1.sql
      2.sql
      ...

  SqlServer
    Dev
      1.sql
      2.sql
        ...
    Prod
      1.sql
      2.sql
      ...

```

When the Updater executes the batch `1.sql` the version of the database is updated to 1, so next time it tries to update, this batch will be skipped.

This convention in the path applies to web resources too.

So, if we have the batches stored in `d:\my_files` we should add a call to UpdateBuilder:

```csharp
    ...
    .WithFileBatchStrategy("d:\\my_files")
```

If we store the batch files in a web server, we can do:

```csharp
    .WithWebBatchStrategy(options => new WebBatchStrategy(new Uri("https://my.server.io/path/to/batches"), request =>
        {
            request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", "...");
            return Task.CompletedTask;
        }, options.Logger, options.Environment));
```

If we store our batch files in Azure:

```csharp
    BlobContainerClient blobContainerClient = ...

    ...
        .WithAzureBlobBatchStrategy(blobContainerClient);
```

If we store our batch files in Aws:

```csharp
    IAmazonS3 awsS3Client = ...

    ...
        .WithAwsS3BatchStrategy(awsS3Client, "my-bucket-name");
```

#### 2.3 Add DatabseEngines to the Builder

If you need Sql Server:

```csharp
    .AddSqlServerEngine()
```

If you need MySql/MariaDb:

```csharp
    .AddMySqlServerEngine()
```

If you need PostgreSql:

```csharp
    .AddPostgreSqlServerEngine()
```

#### 2.4 Set a Logger of type Microsoft.Extensions.Logging.ILogger to the Builder

Add logger that you love, and get a reference to `Microsoft.Extensions.Logging.ILogger` to the Builder.

For example, for Serilog, an example use would be:
    
```csharp
    Logger serilogLogger = new LoggerConfiguration()
        .MinimumLevel.Verbose()
        .Enrich.FromLogContext()
        .WriteTo.Console()
        .WriteTo.File(new CompactJsonFormatter(), "log.txt")
        .CreateLogger();

    using ILoggerFactory loggerFactory = LoggerFactory.Create(builder => builder.AddSerilog(serilogLogger, dispose: true));
    ILogger<Program> logger = loggerFactory.CreateLogger<Program>();

    ...
    .WithLogger(logger)
```

#### 2.5 Optionally set the environment that is going to execute to the Builder

```csharp
    .WithEnvironment("Dev");
```

#### 2.6 Build

```csharp
UpdateManager updateManager = updateBuilder.Build();
```

#### 2.7 Update the databases:

We can now update the databases and check the results. 

```csharp
IEnumerable<UpdateResult> results = await updateManager.UpdateAsync();
foreach (UpdateResult resultFailed in results.Where(result => result.Error is not null))
{
    Console.WriteLine($"Source {resultFailed.Source} couldn't be updated. Details: {resultFailed.Error.Message}");
    Console.WriteLine($"Original Version was: {resultFailed.OriginalVersion}, and ConnectionString was: {resultFailed.ConnectionString}");
}
```