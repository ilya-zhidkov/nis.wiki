## Setup

### Core

1. Apply existing database migrations

    ```bash
    Nis.Core> dotnet ef database update
    ```

2. Locate database on disk

    ```bash
   # Change directory to user's folder
   > cd C:\Users\<username>\AppData\Roaming
   
   # Enter into SQLite environment
   > C:\Users\<username>\AppData\Roaming sqlite3
   
   # Preview database schema in SQLite
   sqlite> .open nis.db
   ```

### Web API

1. Ensure that self-signed certificates have been enabled

    ```bash
    dotnet dev-certs https --check
    dotnet dev-certs https --trust
    ```

2. Listen for changes on https://localhost:5001

    ```bash
    Nis.Api> dotnet watch run
    ```

2.1. Feel free to download the latest [Postman collection](https://github.com/ilya-zhidkov/nis/blob/master/assets/postman/nis.postman_collection.json)

3. Inspect Swagger Open API Specification

    ```bash
    https://localhost:5001/swagger
    ```

### WPF

> **_NOTE:_**  _Ensure that Web API is running._

1. Set **Nis.WpfApp** as a startup project (if not already).
2. Press `F5` to run in debug mode or `Ctrl + F5` to start without debugging.

### Tests

   ```bash
   tests/Nis.WpfApp.UnitTests> dotnet test

   # When executing WPF integration tests, make sure API project is running.
   Nis.Api> dotnet watch run

   tests/Nis.WpfApp.IntegrationTests> dotnet test

   # API doesn't have to be running.
   tests/Nis.Api.IntegrationTests> dotnet test
   ```
