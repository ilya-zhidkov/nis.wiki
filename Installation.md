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

1. Listen for changes on https://localhost:5001

    ```bash
    Nis.Api> dotnet watch run
    ```

2. Inspect Swagger Open API Specification

    ```bash
    https://localhost:5001/
    ```

2.1. Feel free to download the latest [Postman collection](https://github.com/ilya-zhidkov/nis/blob/master/assets/postman/nis.postman_collection.json)

### WPF

> **_NOTE:_**  _Ensure that Web API is running!_

1. Set **Nis.WpfApp** as a startup project (if not already).
2. Press `F5` to run in debug mode or `Ctrl + F5` to start without debugging.

### Tests

   ```bash
   # Switch to test environment
   tests> setx ASPNETCORE_ENVIRONMENT "Test"
   
   # IMPORTANT! Reload the command-line window.
   
   # Check if the environment variable has been set.
   tests> set ASPNETCORE_ENVIRONMENT
   ```
