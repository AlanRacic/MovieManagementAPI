# MovieManagementAPI

### ASP.NET Core REST API and MVC client with EF Core, SQL Server, repository-based data access and automated testing

MovieManagementAPI is a .NET 10 solution for managing movie records through a REST API and a separate ASP.NET Core MVC client.

The API provides CRUD operations, title-based search, sorting and server-side pagination. The MVC client communicates with the API asynchronously through a named HTTP client configured with `IHttpClientFactory`.

The solution separates API behavior, HTTP communication, persistence and automated testing across four projects.

---

## Engineering Highlights

| Area | Implementation |
|---|---|
| Application architecture | Separate REST API, MVC client, persistence library and test project |
| API design | Controller-based REST endpoints with HTTP status codes |
| HTTP integration | Named HttpClient, IHttpClientFactory and asynchronous JSON communication |
| Data access | Repository Pattern, dependency injection and EF Core |
| Query composition | Database-side filtering, sorting and pagination using IQueryable |
| Error handling | Centralized exception handling and ProblemDetails |
| Automated testing | 16 xUnit test cases using EF Core InMemory and a lightweight test repository |
| Database setup | Reproducible SQL Server schema through a dedicated SQL script |

---

## Solution Architecture

The solution consists of four projects with distinct responsibilities.

| Project | Responsibility |
|---|---|
| [Movies.API](Movies.API) | REST endpoints, HTTP responses, dependency registration and application configuration |
| [Movies.Client](Movies.Client) | MVC interface, Razor views and HTTP communication with the API |
| [Movies.Data](Movies.Data) | Entity models, database context, repository interface and implementation |
| [Movies.Tests](Movies.Tests) | Automated controller tests with isolated data sources |

The MVC client communicates with the API over HTTP. Database access is handled by the API through the repository abstraction.

The client does not require a direct SQL Server connection.

### Request flow

1. The MVC client receives a browser request.
2. `IHttpClientFactory` creates the configured HTTP client.
3. The client sends an HTTP request to the REST API.
4. `MoviesController` delegates the operation to `IMovieRepository`.
5. `MovieRepository` executes the database operation through EF Core.
6. The API returns an HTTP response containing the requested data.
7. The MVC client deserializes the response and renders the Razor view.

---

## REST API

The API exposes six endpoints for movie management and search.

| Method | Endpoint | Purpose | Success response |
|---|---|---|---|
| `GET` | `/api/Movies` | Retrieve all movies | `200 OK` |
| `GET` | `/api/Movies/{id}` | Retrieve a movie by ID | `200 OK` |
| `POST` | `/api/Movies` | Create a movie | `201 Created` |
| `PUT` | `/api/Movies/{id}` | Update an existing movie | `200 OK` |
| `DELETE` | `/api/Movies/{id}` | Delete a movie | `200 OK` |
| `GET` | `/api/Movies/search` | Search, sort and paginate movies | `200 OK` |

### Create a movie

`POST /api/Movies`

```json
{
  "title": "The Matrix",
  "genre": "Science Fiction",
  "releaseYear": 1999
}
```

The API returns `201 Created` with the newly created movie and a location header referencing the corresponding retrieval endpoint.

### Retrieve a movie

`GET /api/Movies/1`

Example response:

```json
{
  "id": 1,
  "title": "The Matrix",
  "genre": "Science Fiction",
  "releaseYear": 1999
}
```

### Update a movie

`PUT /api/Movies/1`

```json
{
  "id": 1,
  "title": "The Matrix",
  "genre": "Action / Science Fiction",
  "releaseYear": 1999
}
```

The identifier in the request body must match the route identifier.

### Delete a movie

`DELETE /api/Movies/1`

The API returns the deleted movie on success.

The identifiers shown above are illustrative. Use the identifiers returned by the application when testing the endpoints.

[View API controller](Movies.API/Controllers/MoviesController.cs) · [View HTTP request examples](Movies.API/Movies.API.http)

---

## Search, Sorting and Pagination

The search endpoint supports optional title filtering, ascending or descending ordering and page-based result retrieval.

### Example request

```http
GET /api/Movies/search?s=Matrix&orderby=asc&per_page=10&page=1
```

### Query parameters

| Parameter | Default | Description |
|---|---|---|
| `s` | Empty string | Filter movies by a substring of the title |
| `orderby` | `asc` | Sort by title in ascending or descending order |
| `per_page` | `10` | Number of results per page |
| `page` | `1` | Requested page number |

### Query implementation

The repository builds the query incrementally using `IQueryable<Movie>`.

```csharp
var query = _context.Movies.AsNoTracking().AsQueryable();

if (!string.IsNullOrWhiteSpace(search))
{
    query = query.Where(movie => movie.Title.Contains(search));
}

query = orderBy.ToLowerInvariant() switch
{
    "desc" => query.OrderByDescending(movie => movie.Title),
    _ => query.OrderBy(movie => movie.Title)
};

if (perPage > 0)
{
    page = Math.Max(page, 1);

    query = query
        .Skip(perPage * (page - 1))
        .Take(perPage);
}

return query.ToList();
```

Filtering, ordering and pagination are composed before query execution.

EF Core translates the composed query into SQL, allowing SQL Server to process the requested result set before materialization.

With pagination enabled, the application retrieves only the requested page of results. Non-positive page sizes disable pagination in the current implementation.

[View repository implementation](Movies.Data/Repositories/MovieRepository.cs)

---

## MVC Client and HTTP Integration

`Movies.Client` is a separate ASP.NET Core MVC application that consumes the REST API.

The interface supports:

- Listing available movies
- Creating new movies
- Viewing individual movie details

The API provides additional update, delete and search operations that can be accessed directly through HTTP requests.

### Named HTTP client

The API base address is supplied through application configuration.

```json
{
  "MoviesApi": {
    "BaseUrl": "https://localhost:7253/"
  }
}
```

The named client is registered in `Program.cs`.

```csharp
builder.Services.AddHttpClient("MoviesApi", client =>
{
    client.BaseAddress = new Uri(moviesApiBaseUrl);
});
```

The MVC controller creates the configured client through `IHttpClientFactory`.

```csharp
var client = _httpClientFactory.CreateClient("MoviesApi");

var movies = await client
    .GetFromJsonAsync<List<Movie>>("api/Movies");
```

The application uses `System.Net.Http.Json` for asynchronous JSON serialization and deserialization.

Keeping the API base address in configuration allows the target environment to change without modifying controller code.

[View client configuration](Movies.Client/Program.cs) · [View MVC controller](Movies.Client/Controllers/HomeController.cs)

---

## Data Access and Repository Pattern

The `Movies.Data` class library encapsulates database access through `IMovieRepository` and its EF Core implementation.

The repository provides operations for:

- Retrieving movie records
- Looking up movies by identifier
- Creating, updating and deleting records
- Composing filtered, sorted and paginated queries

The API registers the repository through dependency injection.

```csharp
builder.Services.AddScoped<IMovieRepository, MovieRepository>();
```

Read-only queries use `AsNoTracking()` to avoid unnecessary entity tracking.

Update and delete operations retrieve tracked entities before persisting changes.

Nullable repository return types allow the controller to distinguish missing records from successful operations.

[View repository interface](Movies.Data/Interfaces/IMovieRepository.cs) · [View repository implementation](Movies.Data/Repositories/MovieRepository.cs) · [View database context](Movies.Data/Models/MovieManagementContext.cs)

---

## Database Model

Movie records are stored in the `dbo.Movie` table.

| Column | SQL Server type | Description |
|---|---|---|
| `ID` | `int IDENTITY` | Primary key |
| `Title` | `nvarchar(200)` | Required movie title |
| `Genre` | `nvarchar(50)` | Optional genre |
| `ReleaseYear` | `int` | Optional release year |

The database schema is provided through a SQL setup script.

[View movie entity](Movies.Data/Models/Movie.cs) · [View database schema](database/setup.sql)

---

## Error Handling and API Responses

The API uses HTTP status codes to communicate operation outcomes.

| Status | Scenario |
|---|---|
| `200 OK` | Successful retrieval, update or deletion |
| `201 Created` | Successful movie creation |
| `400 Bad Request` | Invalid request data or mismatched movie identifiers |
| `404 Not Found` | Requested movie does not exist |
| `500 Internal Server Error` | Unexpected server-side failure |

Unexpected exceptions are handled centrally through the ASP.NET Core exception-handling pipeline.

```csharp
builder.Services.AddProblemDetails();
```

```csharp
app.UseExceptionHandler();
```

This keeps unexpected exception handling separate from controller actions and supports standardized error responses through ProblemDetails.

[View API configuration](Movies.API/Program.cs)

---

## Automated Testing

The `Movies.Tests` project contains **16 automated test cases** implemented with xUnit v3.

The test suite uses two complementary approaches to isolate controller behavior from the local SQL Server environment.

### 1. EF Core InMemory

Controller tests use the application repository implementation with an isolated EF Core InMemory database.

The tests initialize their own movie data, allowing controller and repository behavior to be exercised without depending on existing SQL Server records.

### 2. Lightweight test repository

Additional tests use a dedicated implementation of `IMovieRepository` backed by an in-memory collection.

This approach isolates controller behavior from EF Core and allows the tests to exercise HTTP action results using predictable data.

### Tested scenarios

- Retrieving movie collections
- Retrieving existing movies by identifier
- Handling missing movie records
- Rejecting invalid model state
- Creating valid movie records
- Deleting existing records
- Handling deletion requests for missing records

### Run the tests

From the repository root:

```bash
dotnet test Movies.Tests/Movies.Tests.csproj
```

The controller tests can run independently of the SQL Server instance, API process and MVC client.

The in-memory test approaches cover controller behavior and selected data-access scenarios. SQL Server-specific query translation and relational behavior require separate database integration testing.

[View controller tests](Movies.Tests/MoviesControllerTest.cs) · [View additional controller tests](Movies.Tests/MoviesControllerTestWithDummyDb.cs) · [View test repository](Movies.Tests/TestRepo.cs)

---

## Configuration

### REST API

The SQL Server connection string is configured in `Movies.API/appsettings.json` using `ConnectionStrings:MoviesDB`.

| Setting | Default development value |
|---|---|
| SQL Server instance | `.\SQLEXPRESS` |
| Database | `MovieManagementDb` |
| Authentication | Windows Integrated Security |

### MVC Client

The API base address is configured in `Movies.Client/appsettings.json` using `MoviesApi:BaseUrl`.

| Setting | Default development value |
|---|---|
| API base URL | `https://localhost:7253/` |

---

## Running Locally

### Prerequisites

- .NET 10 SDK
- SQL Server or SQL Server Express
- SQL Server Management Studio or another compatible SQL client
- Trusted ASP.NET Core HTTPS development certificate
- Visual Studio 2026 or another compatible development environment (optional)

### 1. Clone the repository

```bash
git clone https://github.com/AlanRacic/MovieManagementAPI.git
cd MovieManagementAPI
```

### 2. Prepare the database

Open [database/setup.sql](database/setup.sql) in SQL Server Management Studio and execute it against your local development SQL Server instance.

The script creates the `MovieManagementDb` database and `dbo.Movie` table if they do not already exist.

### 3. Review the configuration

- Verify `ConnectionStrings:MoviesDB` in `Movies.API/appsettings.json`.
- Verify `MoviesApi:BaseUrl` in `Movies.Client/appsettings.json`.

### 4. Restore dependencies

```bash
dotnet restore
```

### 5. Start the REST API

From the repository root, run:

```bash
dotnet run --project Movies.API/Movies.API.csproj --launch-profile https
```

Default development endpoint:

```text
https://localhost:7253/api/Movies
```

The OpenAPI document is available in the Development environment at:

```text
https://localhost:7253/openapi/v1.json
```

Keep the API running while using the MVC client.

### 6. Start the MVC client

Open a second terminal in the repository root and run:

```bash
dotnet run --project Movies.Client/Movies.Client.csproj --launch-profile https
```

Default development address:

```text
https://localhost:7008
```

### 7. Explore the application

1. Open `https://localhost:7008/Home/CreateMovie`.
2. Create a movie using the MVC form.
3. Open `https://localhost:7008/Home/GetMovies` to view the movie list.
4. Select a movie to inspect its details.
5. Open `https://localhost:7253/api/Movies` to inspect the JSON response.
6. Use the search endpoint to explore filtering, sorting and pagination.

The repository also includes an [HTTP request file](Movies.API/Movies.API.http) for testing selected endpoints directly from a compatible development environment.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Language | C# |
| Framework | .NET 10, ASP.NET Core Web API, ASP.NET Core MVC |
| HTTP communication | IHttpClientFactory, HttpClient, System.Net.Http.Json |
| Data access | Entity Framework Core, LINQ, IQueryable |
| Database | SQL Server |
| Architecture | Repository Pattern, dependency injection |
| API design | REST, JSON, OpenAPI, ProblemDetails |
| Presentation | Razor, Bootstrap |
| Testing | xUnit v3, EF Core InMemory, test repository |

---

## Design Scope

MovieManagementAPI focuses on the interaction between a REST API, an independent MVC client and a repository-based persistence layer.

The implementation demonstrates how HTTP communication, controller behavior, database queries and automated tests can be organized across separate .NET projects.

The REST API provides full CRUD and search functionality, while the MVC client covers movie creation, listing and details through asynchronous HTTP communication.

---

## License

This project is licensed under the [MIT License](LICENSE).
