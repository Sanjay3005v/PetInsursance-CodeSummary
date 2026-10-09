# Pet Insurance POC — Complete Presentation Guide & Codebase Reference

> **Purpose:** This document teaches you everything you need to present the project confidently, answer deep technical questions, and understand the code from the inside out. Share this with any AI session for full codebase context.

---

## Table of Contents

1. [Project Overview & Story](#1-project-overview--story)
2. [Architecture & Folder Structure](#2-architecture--folder-structure)
3. [Data Models & Relationships](#3-data-models--relationships)
4. [API Endpoints — Full Reference](#4-api-endpoints--full-reference)
5. [Complete Workflow Walkthrough](#5-complete-workflow-walkthrough)
6. [C# Concepts Deep Dive — async/await, Task, Generics](#6-c-concepts-deep-dive--asyncawait-task-generics)
7. [Design Patterns Used](#7-design-patterns-used)
8. [Key Code Explained Line-by-Line](#8-key-code-explained-line-by-line)
9. [Testing Strategy](#9-testing-strategy)
10. [Configuration & Settings System](#10-configuration--settings-system)
11. [Common Interview Questions & Answers](#11-common-interview-questions--answers)
12. [Quick Cheat Sheet — Where to Find What](#12-quick-cheat-sheet--where-to-find-what)

---

## 1. Project Overview & Story

**What is it?**
A backend REST API for managing pet insurance quotes, built with ASP.NET Core 9, Entity Framework Core, and SQLite. It lets an agent (or UI) create, search, update, convert, and cancel insurance quotes for pets.

**The real-world flow:**
1. A customer wants to insure their pet → they submit details (name, pet info, coverage preferences).
2. The system checks eligibility, calculates a monthly premium, and creates a quote valid for 30 days.
3. The agent can update, recalculate (with/without discount), convert to a policy, or cancel the quote.
4. Data can be bulk exported/imported via Excel (`.xlsx`) for reporting and migration.
5. All endpoints are protected by JWT authentication.

**Tech stack:**
| Layer | Technology |
|-------|-----------|
| Framework | ASP.NET Core 9 Web API |
| ORM | Entity Framework Core (Code-First) |
| Database | SQLite (dev) |
| Auth | JWT Bearer Tokens |
| Password Hashing | BCrypt.Net |
| Excel | ClosedXML |
| Testing | NUnit + Moq + FluentAssertions |

---

## 2. Architecture & Folder Structure

```
PetInsurancePOC/
├── PetInsurance/                    ← Main Web API project
│   ├── Program.cs                   ← App bootstrap, DI, middleware pipeline
│   ├── Controllers/
│   │   ├── AuthController.cs        ← Register & Login
│   │   ├── QuotesController.cs      ← All quote CRUD operations
│   │   └── ExcelController.cs       ← Import/Export Excel
│   ├── Services/
│   │   ├── Interfaces/              ← Contracts (IQuoteService, etc.)
│   │   ├── QuoteService.cs          ← Core business logic
│   │   ├── PremiumCalculatorService.cs ← Premium math
│   │   ├── AuthService.cs           ← Register/Login logic
│   │   ├── JwtService.cs            ← Token generation
│   │   └── ExcelService.cs          ← Import/Export logic
│   ├── Repositories/
│   │   ├── Interfaces/              ← IQuoteRepository, etc.
│   │   ├── QuoteRepository.cs       ← DB queries for quotes (LINQ heavy)
│   │   ├── CustomerRepository.cs
│   │   ├── PetRepository.cs
│   │   ├── QuoteCoverageRepository.cs
│   │   └── UserRepository.cs
│   ├── Models/                      ← EF Core entities
│   │   ├── Customer.cs, Pet.cs, Quote.cs, QuoteCoverage.cs
│   │   ├── AppUser.cs, QuoteStatus.cs (enum)
│   ├── DTOs/                        ← Request/Response shapes
│   │   ├── CreateQuoteDto.cs, UpdateQuoteDto.cs, SearchQuoteDto.cs
│   │   ├── QuoteDetailsDto.cs, QuoteListDto.cs
│   │   ├── PagedResultDto.cs        ← Generic paged wrapper
│   │   ├── DashboardDto.cs, LoginDto.cs, LoginResponseDto.cs
│   ├── Data/
│   │   └── AppDbContext.cs          ← EF Core DbContext + relationships
│   ├── Middleware/
│   │   └── GlobalExceptionMiddleware.cs ← Centralized error handling
│   ├── Exceptions/
│   │   └── BusinessRuleException.cs  ← Custom exception type
│   └── Settings/
│       ├── PremiumSettings.cs       ← Config model for premium rules
│       └── JwtSettings.cs           ← Config model for JWT
│
└── PetInsuranceTests/               ← Unit & integration tests
    ├── QuoteServiceTests.cs         ← Mocked unit tests
    ├── PremiumCalculatorServiceTests.cs
    ├── ExcelServiceTests.cs         ← In-memory SQLite integration tests
    ├── QuoteRepositoryLinqTests.cs  ← LINQ query tests
    └── QuotesControllerTests.cs
```

**The layered pattern:**
```
HTTP Request → Controller → Service (business logic) → Repository (data) → DbContext → SQLite
```
Each layer only talks to the layer directly below it. Controllers never touch DbContext.

---

## 3. Data Models & Relationships

### Entity Relationship Diagram

```
AppUser
  └─ (standalone — for auth only)

Customer (1) ─────────────────────────── (M) Pet
    │                                          │
    │ (1:M)                               (1:M)│
    ▼                                          ▼
  Quote ◄─────────────────────────────── Quote
    │
    │ (1:1)
    ▼
QuoteCoverage
```

### Model Details

#### `Customer`
```csharp
public class Customer
{
    public int CustomerId { get; set; }
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;   // used as unique identifier
    public string Phone { get; set; } = string.Empty;
    public string ZipCode { get; set; } = string.Empty;
    public ICollection<Pet> Pets { get; set; } = [];      // navigation
    public ICollection<Quote> Quotes { get; set; } = [];  // navigation
}
```
> **Key point:** When creating a quote, the system looks up the customer by **email**. If not found, it creates a new customer. This is upsert behaviour.

#### `Pet`
```csharp
public class Pet
{
    public int PetId { get; set; }
    public int CustomerId { get; set; }           // FK
    public string PetName { get; set; }
    public string Species { get; set; }           // e.g. "Dog", "Cat"
    public string Breed { get; set; }
    public DateOnly DateOfBirth { get; set; }     // DateOnly — not DateTime
    public string Gender { get; set; }
    public bool HasPreExistingCondition { get; set; }
    public Customer? Customer { get; set; }       // navigation (nullable)
    public ICollection<Quote> Quotes { get; set; } = [];
}
```

#### `Quote`
```csharp
public class Quote
{
    public int QuoteId { get; set; }
    public string QuoteNumber { get; set; }       // e.g. "QT-A1B2C3D4E5"
    public int CustomerId { get; set; }
    public int PetId { get; set; }
    public DateTime CreatedDate { get; set; }
    public DateTime ExpiryDate { get; set; }      // CreatedDate + 30 days
    public QuoteStatus Status { get; set; }
    // Premium Breakdown
    public decimal BasePremium { get; set; }
    public decimal AgeAdjustment { get; set; }
    public decimal WellnessAmount { get; set; }
    public decimal DiscountAmount { get; set; }
    public decimal FinalPremium { get; set; }
    // Navigation properties
    public Customer? Customer { get; set; }
    public Pet? Pet { get; set; }
    public QuoteCoverage? QuoteCoverage { get; set; }
}
```

#### `QuoteCoverage` (1-to-1 with Quote)
```csharp
public class QuoteCoverage
{
    public int QuoteCoverageId { get; set; }
    public int QuoteId { get; set; }              // FK to Quote
    public decimal AnnualLimit { get; set; }      // e.g. 5000
    public decimal Deductible { get; set; }       // e.g. 250
    public decimal ReimbursementPct { get; set; } // e.g. 0.80 = 80%
    public bool Wellness { get; set; }
    public Quote? Quote { get; set; }
}
```

#### `QuoteStatus` (enum)
```csharp
public enum QuoteStatus { Drafts, Active, Converted, Expired, Cancelled }
```

#### `AppDbContext` — How relationships are configured
```csharp
// Customer → Pets (1:M)
modelBuilder.Entity<Customer>()
    .HasMany(c => c.Pets)
    .WithOne(p => p.Customer)
    .HasForeignKey(p => p.CustomerId);

// Quote → QuoteCoverage (1:1)
modelBuilder.Entity<Quote>()
    .HasOne(q => q.QuoteCoverage)
    .WithOne(qc => qc.Quote)
    .HasForeignKey<QuoteCoverage>(qc => qc.QuoteId);
```
> **Why Fluent API instead of Data Annotations?** Fluent API in `OnModelCreating` gives more control and keeps models clean.

---

## 4. API Endpoints — Full Reference

### Auth (no JWT required)
| Method | Route | Action |
|--------|-------|--------|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Get JWT token |

### Quotes (JWT required — `[Authorize]`)
| Method | Route | Action | Returns |
|--------|-------|--------|---------|
| POST | `/api/quotes` | Create quote | `201 Created` + `{ QuoteId }` |
| GET | `/api/quotes` | Search/list quotes (paginated) | `PagedResultDto<QuoteListDto>` |
| GET | `/api/quotes/{id}` | Get single quote details | `QuoteDetailsDto` |
| PUT | `/api/quotes/{id}` | Update quote | `200 OK` |
| POST | `/api/quotes/{id}/convert` | Convert to policy | `200 OK` |
| POST | `/api/quotes/{id}/recalculate` | Recalculate premium | `200 OK` |
| DELETE | `/api/quotes/{id}` | Cancel quote | `200 OK` |

### Excel (JWT required)
| Method | Route | Action |
|--------|-------|--------|
| POST | `/api/excel/quotes/import` | Import quotes from `.xlsx` |
| GET | `/api/excel/quotes/export` | Download quotes as `.xlsx` |

---

## 5. Complete Workflow Walkthrough

### Create Quote — Step by Step

**Endpoint:** `POST /api/quotes`

**Request body (CreateQuoteDto):**
```json
{
  "firstName": "Alice", "lastName": "Smith",
  "email": "alice@example.com", "phone": "555-1234", "zipCode": "12345",
  "petName": "Max", "species": "Dog", "breed": "Labrador",
  "dateOfBirth": "2021-06-01", "gender": "Male",
  "hasPreExistingCondition": false,
  "annualLimit": 5000, "deductible": 250,
  "reimbursementPct": 0.80, "wellness": true
}
```

**What happens inside `QuoteService.CreateQuoteAsync()`:**

```
Step 1: Validate inputs
  ├─ Email not empty → throw BusinessRuleException
  ├─ PetName not empty → throw BusinessRuleException
  ├─ petAge = Today.Year - DateOfBirth.Year
  ├─ petAge <= 0 → throw BusinessRuleException
  └─ petAge > MaxEligibleAge (15) → throw BusinessRuleException

Step 2: Upsert Customer (by email)
  ├─ _customerRepository.GetCustomerByEmailAsync(email)
  └─ if null → create new Customer, SaveChangesAsync()

Step 3: Upsert Pet (by CustomerId + PetName)
  ├─ _petRepository.GetPetByCustomerAndNameAsync(customerId, petName)
  └─ if null → create new Pet, SaveChangesAsync()

Step 4: Duplicate check
  ├─ HasDuplicateActiveQuoteAsync(customerId, petId, annualLimit, deductible, reimbursementPct, wellness)
  └─ if true → throw BusinessRuleException("Duplicate active quote exists.")

Step 5: Calculate premium
  └─ _premiumCalculatorService.CalculatePremium(petAge, wellness, applyDiscount: false)
     returns (BasePremium, AgeAdjustment, WellnessAmount, DiscountAmount, FinalPremium)

Step 6: Create Quote
  ├─ QuoteNumber = $"QT-{Guid.NewGuid():N}"[..10]  ← first 10 chars of a GUID
  ├─ ExpiryDate = DateTime.UtcNow.AddDays(30)
  ├─ Status = QuoteStatus.Active
  ├─ Store premium breakdown
  └─ SaveChangesAsync()

Step 7: Create QuoteCoverage (1:1 with Quote)
  └─ AnnualLimit, Deductible, ReimbursementPct, Wellness → SaveChangesAsync()

Step 8: Log & return QuoteId
  └─ _logger.LogInformation("Quote created {QuoteNumber}", quote.QuoteNumber)
```

### Premium Calculation

**File:** `PremiumCalculatorService.cs`

The settings come from `appsettings.Development.json`:
```json
"PremiumSettings": {
    "BasePremium": 100,
    "SeniorPetAge": 8,
    "SeniorPetAdjustment": 50,
    "WellnessAmount": 25,
    "DiscountAmount": 10,
    "MaxEligibleAge": 15
}
```

**Formula:**
```
FinalPremium = BasePremium
             + AgeAdjustment   (if petAge >= SeniorPetAge, add SeniorPetAdjustment)
             + WellnessAmount  (if wellnessSelected)
             - DiscountAmount  (if applyDiscount)

FinalPremium = Math.Max(0, FinalPremium)  ← cannot go negative
```

**Example:** Dog, age 3, wellness = true, no discount
```
100 (base) + 0 (not senior) + 25 (wellness) - 0 (no discount) = $125/month
```

**Example:** Senior dog, age 10, wellness = true, with discount
```
100 + 50 (senior) + 25 (wellness) - 10 (discount) = $165/month
```

---

## 6. C# Concepts Deep Dive — async/await, Task, Generics

> **This is the section they grilled you on. Master every bit of this.**

### 6.1 What is `Task<T>`?

`Task<T>` is a promise that some work will complete **in the future** and return a value of type `T`. When an operation is I/O-bound (database queries, file reads, network calls), you return a `Task` so the thread is not blocked while waiting.

```csharp
// Without async: thread blocked waiting for DB
public Quote GetQuote(int id)
{
    return _context.Quotes.FirstOrDefault(q => q.QuoteId == id); // Thread BLOCKED
}

// With async: thread released back to pool while waiting
public async Task<Quote?> GetQuoteByIdAsync(int id)
{
    return await _context.Quotes.FirstOrDefaultAsync(q => q.QuoteId == id); // Thread FREE
}
```

**`Task` vs `Task<T>`:**
- `Task` = "I will complete, but return nothing" (like `void` but awaitable)
- `Task<T>` = "I will complete and return a value of type T"

**In this project:**
```csharp
Task<int>         CreateQuoteAsync(...)      // returns the new QuoteId
Task<Quote?>      GetQuoteByIdAsync(int id)  // returns Quote or null
Task<bool>        UpdateQuoteAsync(...)      // returns success flag
Task              SaveQuoteChangesAsync()    // returns nothing
Task<byte[]>      ExportQuotesToExcelAsync() // returns file bytes
```

### 6.2 async / await keywords

`async` marks a method as asynchronous. `await` suspends the method, releases the thread, and resumes when the Task completes.

**Rule:** If a method has `await` inside it, it MUST be marked `async`. The return type must be `Task` or `Task<T>`.

```csharp
// From QuoteService.cs — CreateQuoteAsync
public async Task<int> CreateQuoteAsync(CreateQuoteDto dto)
{                                           // ↑ async + Task<int>
    var customer = await _customerRepository.GetCustomerByEmailAsync(dto.Email);
    //            ↑ await suspends here, thread is released
    //              when GetCustomerByEmailAsync completes, execution resumes
    
    await _customerRepository.SaveCustomerChangesAsync();
    //    ↑ no return value needed, just await completion
    
    return quote.QuoteId;  // This wraps into a completed Task<int> automatically
}
```

**What if you don't await?**
```csharp
// BAD — fire and forget, quote might not be saved before returning
_quoteRepository.SaveQuoteChangesAsync(); // returns Task but we ignore it

// GOOD
await _quoteRepository.SaveQuoteChangesAsync(); // wait for it to complete
```

### 6.3 async void vs async Task

```csharp
// BAD — exceptions cannot be caught by callers
public async void DoSomething() { ... }

// GOOD — callers can await and catch exceptions
public async Task DoSomethingAsync() { ... }
```
> **Exception:** ASP.NET event handlers sometimes require `async void`, but avoid in services.

### 6.4 Generics (`T`)

Generics let you write code that works with **any type** without losing type safety.

#### `PagedResultDto<T>` — the key generic in this project

```csharp
// File: DTOs/PagedResultDto.cs
public class PagedResultDto<T>
{
    public List<T> Items { get; set; } = new();    // T can be anything
    public int TotalCount { get; set; }
    public int PageNumber { get; set; }
    public int PageSize { get; set; }
    public int TotalPages => (int)Math.Ceiling((double)TotalCount / (PageSize > 0 ? PageSize : 10));
}
```

**How it's used:**
```csharp
// IQuoteService.cs
Task<PagedResultDto<QuoteListDto>> GetQuotesAsync(SearchQuoteDto dto);
//                      ↑ T = QuoteListDto — the Items list will be List<QuoteListDto>
```

```csharp
// QuoteService.cs — building the paged result
return new PagedResultDto<QuoteListDto>   // T is fixed to QuoteListDto here
{
    Items = items,            // List<QuoteListDto>
    TotalCount = totalCount,
    PageNumber = dto.PageNumber > 0 ? dto.PageNumber : 1,
    PageSize   = dto.PageSize  > 0 ? dto.PageSize  : 10
};
```

**Why not just use `PagedResult` with `List<object>`?**
- `List<object>` loses type information — you can't access `.QuoteId` without casting.
- `PagedResultDto<T>` gives you `items[0].QuoteId` directly, with full IntelliSense and compile-time checking.

#### Generic method in `ExcelService` — `GetVal<T>`

```csharp
// File: ExcelService.cs
private static T? GetVal<T>(IXLCell? cell)
{
    if (cell is null || cell.IsEmpty()) return default; // default(T) = null for classes, 0 for int, false for bool
    try
    {
        return cell.GetValue<T>(); // ClosedXML generic method
    }
    catch
    {
        return default;
    }
}
```

**Usage:**
```csharp
int excelCustomerId = GetVal<int>(GetCell(row, custMap, "CustomerId", 1));
string email        = GetVal<string>(GetCell(row, custMap, "Email", 4))?.Trim() ?? "";
bool preExisting    = ParseBool(GetCell(row, petMap, "HasPreExistingCondition", 8));
```
> The same method `GetVal<T>` reads any type from a cell — no overloading needed.

#### `IOptions<T>` — generic configuration injection

```csharp
// File: PremiumCalculatorService.cs
public PremiumCalculatorService(IOptions<PremiumSettings> settings)
{
    _settings = settings.Value;  // .Value unwraps the T from IOptions<T>
}
```

```csharp
// File: Program.cs
builder.Services.Configure<PremiumSettings>(builder.Configuration.GetSection("PremiumSettings"));
//                          ↑ T tells Configure which class to bind the JSON section to
```

#### `DbSet<T>` — EF Core generic
```csharp
// File: AppDbContext.cs
public DbSet<Customer> Customers => Set<Customer>();  // T = Customer
public DbSet<Quote>    Quotes    => Set<Quote>();     // T = Quote
```

### 6.5 Value Tuples (named tuples) — key pattern in this project

C# value tuples let you return multiple values from one method without creating a class.

#### In `IPremiumCalculatorService`
```csharp
// The return type IS a named tuple — not a class
(
    decimal BasePremium,
    decimal AgeAdjustment,
    decimal WellnessAmount,
    decimal DiscountAmount,
    decimal FinalPremium
) CalculatePremium(int petAge, bool wellnessSelected, bool applyDiscount);
```

**Calling it:**
```csharp
var premium = _premiumCalculatorService.CalculatePremium(petAge, dto.Wellness, false);
// Access by name:
quote.BasePremium    = premium.BasePremium;
quote.FinalPremium   = premium.FinalPremium;
```

#### In `SearchQuotesAsync`
```csharp
// Returns both the list AND the count in one call
public async Task<(List<Quote> Items, int TotalCount)> SearchQuotesAsync(SearchQuoteDto dto)

// Called with deconstruction:
var (quotes, totalCount) = await _quoteRepository.SearchQuotesAsync(dto);
```

#### In `ImportQuotesFromExcelAsync`
```csharp
public async Task<(int importedQuotes, int importedCustomers, int importedPets)> ImportQuotesFromExcelAsync(Stream fileStream)

// Called in controller:
var (importedQuotes, importedCustomers, importedPets) = await _excelService.ImportQuotesFromExcelAsync(stream);
```

> **Interview answer:** "Value tuples avoid creating a one-off DTO class for methods that need to return 2-3 related values. The caller uses deconstruction (`var (a, b) = ...`) for clean, readable code."

### 6.6 Nullable Reference Types (`?`)

```csharp
public async Task<Quote?> GetQuoteByIdAsync(int quoteId)  // ? means can return null
//                   ↑ if not found, returns null

// Controller handles it:
var quote = await _quoteService.GetQuoteByIdAsync(id);
if (quote is null) return NotFound();  // null-check before use
return Ok(quote);
```

**Null-conditional operator `?.`:**
```csharp
PetName = quote.Pet?.PetName ?? ""  
// If Pet is null, PetName = "" instead of NullReferenceException
```

### 6.7 `IOptions<T>` Pattern (Options Pattern)

The project uses `Configure<T>()` in `Program.cs` to bind JSON config to strongly-typed classes:

```csharp
// Program.cs
builder.Services.Configure<PremiumSettings>(builder.Configuration.GetSection("PremiumSettings"));
builder.Services.Configure<JwtSettings>(builder.Configuration.GetSection("Jwt"));
```

Then inject `IOptions<T>` in the constructor:
```csharp
public QuoteService(IOptions<PremiumSettings> settings, ...)
{
    _settings = settings.Value;  // access the actual PremiumSettings object
}
```
> **Why:** Avoids magic strings like `config["PremiumSettings:BasePremium"]`. Strongly typed, refactor-safe, testable with `Options.Create(new PremiumSettings {...})`.

---

## 7. Design Patterns Used

### 7.1 Repository Pattern
Abstracts data access. Services work with `IQuoteRepository`, not `AppDbContext` directly.

```
IQuoteRepository (interface)
    └── QuoteRepository (concrete, wraps EF Core)
```

**Benefits:** 
- Swap SQLite for SQL Server without changing service code
- Mock in tests with `Mock<IQuoteRepository>()`

### 7.2 Service Layer / Business Logic Layer
Controllers are thin — no business logic. All rules live in services.

```csharp
// QuotesController — just routes and HTTP concern
public async Task<IActionResult> CreateQuote(CreateQuoteDto dto)
{
    int quoteId = await _quoteService.CreateQuoteAsync(dto); // delegate to service
    return CreatedAtAction(nameof(GetQuote), new { id = quoteId }, new { QuoteId = quoteId });
}
```

### 7.3 Dependency Injection (DI)
All dependencies are injected via constructor. Registered in `Program.cs`:

```csharp
// Scoped = new instance per HTTP request
builder.Services.AddScoped<IQuoteRepository, QuoteRepository>();
builder.Services.AddScoped<IQuoteService, QuoteService>();
builder.Services.AddScoped<IPremiumCalculatorService, PremiumCalculatorService>();
```

**Scoped vs Singleton vs Transient:**
| Lifetime | When | Use for |
|----------|------|---------|
| `Scoped` | Once per HTTP request | DbContext, Repositories, Services |
| `Singleton` | Once for app lifetime | Config, Caches |
| `Transient` | Every time resolved | Lightweight, stateless utilities |

### 7.4 DTO Pattern (Data Transfer Objects)
Models (entities) are NOT returned directly from the API. DTOs are purpose-built shapes:

```
CreateQuoteDto  → what the client sends to create a quote
QuoteDetailsDto → full details returned for GET /quotes/{id}
QuoteListDto    → compact version for the list view
UpdateQuoteDto  → partial updates
SearchQuoteDto  → filter/paging parameters
```

**Why:** Security (don't expose DB IDs you shouldn't), flexibility (return different shapes for different views), versioning.

### 7.5 Options Pattern
Already covered in §6.7 — bind JSON config to typed classes.

### 7.6 Middleware Pipeline
```
Request → CORS → GlobalExceptionMiddleware → Authentication → Authorization → Controllers
```

`GlobalExceptionMiddleware` wraps every request in a try/catch:
```csharp
public async Task InvokeAsync(HttpContext context)
{
    try
    {
        await _next(context);   // pass to next middleware
    }
    catch (BusinessRuleException ex)
    {
        context.Response.StatusCode = 400;
        await context.Response.WriteAsync(JsonSerializer.Serialize(new { ex.Message }));
    }
    catch (Exception ex)
    {
        context.Response.StatusCode = 500;
        await context.Response.WriteAsJsonAsync(new { ex.Message, ex.StackTrace });
    }
}
```

---

## 8. Key Code Explained Line-by-Line

### 8.1 `QuoteRepository.SearchQuotesAsync` — LINQ Chain

```csharp
public async Task<(List<Quote> Items, int TotalCount)> SearchQuotesAsync(SearchQuoteDto dto)
{
    // Start with IQueryable — no DB call yet, just building the query tree
    var query = _context.Quotes
        .Include(q => q.Customer)       // JOIN to customers table
        .Include(q => q.Pet)            // JOIN to pets table
        .Include(q => q.QuoteCoverage)  // JOIN to coverage table
        .AsQueryable();

    // Dynamically add WHERE clauses based on what the client sent
    if (!string.IsNullOrWhiteSpace(dto.SearchQuery))
    {
        var sqLower = dto.SearchQuery.ToLower();
        query = query.Where(q =>
            (q.Customer != null && q.Customer.Email.ToLower().Contains(sqLower)) ||
            (q.Pet != null && q.Pet.PetName.ToLower().Contains(sqLower)) ||
            q.QuoteNumber.ToLower().Contains(sqLower));
        // ↑ EF Core translates this lambda into SQL LIKE clauses
    }

    // Count BEFORE paging — gives us TotalCount for the pager
    int totalCount = await query.CountAsync();  // SELECT COUNT(*) SQL

    // Paging: skip first N pages, take current page
    int pageNumber = dto.PageNumber > 0 ? dto.PageNumber : 1;
    int pageSize   = dto.PageSize   > 0 ? dto.PageSize   : 10;

    var items = await query
        .OrderByDescending(q => q.CreatedDate)           // newest first
        .Skip((pageNumber - 1) * pageSize)               // skip previous pages
        .Take(pageSize)                                   // take current page
        .ToListAsync();                                   // execute SQL, return List<Quote>

    return (items, totalCount);  // value tuple — no class needed
}
```

> **Key talking point:** `IQueryable<T>` allows building SQL dynamically. Nothing hits the DB until `ToListAsync()`, `CountAsync()`, `AnyAsync()`, etc. are called. This is **deferred execution**.

### 8.2 `ExcelService` — `GetColumnMap` (header-driven, resilient import)

```csharp
// Maps Excel column header names to their column index
private static Dictionary<string, int> GetColumnMap(IXLWorksheet ws)
{
    var headerRow = ws.Row(1);
    var map = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase); // case-insensitive
    int lastCol = headerRow.LastCellUsed()?.Address.ColumnNumber ?? 0;
    for (int col = 1; col <= lastCol; col++)
    {
        string headerName = headerRow.Cell(col).GetValue<string>().Trim();
        if (!string.IsNullOrEmpty(headerName) && !map.ContainsKey(headerName))
            map[headerName] = col;
    }
    return map;
}
```

**Why this is clever:** Instead of assuming "Column 3 = Email", it reads the header row to know where "Email" actually is. If columns are reordered, the import still works. Fallback column index is used if header isn't found.

### 8.3 `JwtService.GenerateToken` — JWT creation

```csharp
public string GenerateToken(AppUser user)
{
    // Claims = facts embedded in the token
    var claims = new List<Claim>
    {
        new(ClaimTypes.Name, user.UserName),
        new(ClaimTypes.Role, user.Role)
    };

    // Sign with HMAC-SHA256 using the secret key
    var key         = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_settings.Key));
    var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

    var token = new JwtSecurityToken(
        issuer:             _settings.Issuer,
        audience:           _settings.Audience,
        claims:             claims,
        expires:            DateTime.UtcNow.AddMinutes(_settings.ExpiryMinutes),
        signingCredentials: credentials);

    return new JwtSecurityTokenHandler().WriteToken(token); // serializes to string
}
```

**Token flow:**
1. Client POSTs to `/api/auth/login` → gets back `{ "token": "eyJ..." }`
2. Client includes `Authorization: Bearer eyJ...` header in all subsequent requests
3. ASP.NET Core's JWT middleware validates the token (signature, issuer, audience, expiry)
4. `[Authorize]` on controller rejects requests without a valid token

### 8.4 `BusinessRuleException` — Custom Exception

```csharp
public class BusinessRuleException : Exception
{
    public BusinessRuleException(string message) : base(message) { }
}
```

**Thrown in services:**
```csharp
throw new BusinessRuleException("Pet is not eligible.");
```

**Caught in middleware (400 Bad Request):**
```csharp
catch (BusinessRuleException ex)
{
    context.Response.StatusCode = 400;
    await context.Response.WriteAsync(JsonSerializer.Serialize(new { ex.Message }));
}
```
> **Why not just return `BadRequest()` from the controller?** Because business rule violations can happen deep inside services that don't have access to the HTTP context. The exception bubbles up and the middleware catches it, keeping services clean.

### 8.5 Excel Export — `using var` and `MemoryStream`

```csharp
public async Task<byte[]> ExportQuotesToExcelAsync()
{
    using var workbook = new XLWorkbook();  // ← "using" = auto-dispose (IDisposable)
    // ... populate worksheets ...
    
    var ms = new MemoryStream();
    workbook.SaveAs(ms);     // write workbook bytes into in-memory stream
    ms.Position = 0;         // reset to beginning (important!)
    var bytes = ms.ToArray(); // copy stream to byte array
    ms.Dispose();
    return bytes;            // controller returns as file download
}
```

**In the controller:**
```csharp
var fileBytes = await _excelService.ExportQuotesToExcelAsync();
return File(
    fileBytes,
    "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
    $"PetInsurance_Quotes_{DateTime.UtcNow:yyyyMMddHHmmss}.xlsx");
```

### 8.6 Deconstruction in ExcelController

```csharp
// ExcelController.cs
using var stream = file.OpenReadStream();
var (importedQuotes, importedCustomers, importedPets) 
    = await _excelService.ImportQuotesFromExcelAsync(stream);
//   ↑ tuple deconstruction — maps each element of the returned tuple to a named variable
```

---

## 9. Testing Strategy

### 9.1 Test Projects Used
| Package | Purpose |
|---------|---------|
| NUnit | Test framework (`[TestFixture]`, `[Test]`, `[SetUp]`) |
| Moq | Mock dependencies (`Mock<IInterface>`) |
| FluentAssertions | Readable assertions (`.Should().Be()`) |
| Microsoft.Data.Sqlite | In-memory SQLite for integration tests |

### 9.2 Unit Tests with Mocking — `QuoteServiceTests`

**Pattern:**
```csharp
[TestFixture]
public class QuoteServiceTests
{
    private Mock<ICustomerRepository> _mockCustomerRepo = null!;
    private QuoteService _quoteService = null!;

    [SetUp]
    public void Setup()
    {
        _mockCustomerRepo = new Mock<ICustomerRepository>();
        // Configure mock: "when GetCustomerByEmailAsync is called with this email, return this customer"
        _mockCustomerRepo.Setup(r => r.GetCustomerByEmailAsync("alice@example.com"))
                         .ReturnsAsync(new Customer { CustomerId = 1 });

        _quoteService = new QuoteService(_mockCustomerRepo.Object, ...);
    }

    [Test]
    public async Task CreateQuoteAsync_ValidInput_CalculatesPremiumAndSets30DayExpiry()
    {
        // Arrange — set up mocks
        _mockCalculator.Setup(c => c.CalculatePremium(3, true, false))
                       .Returns((50, 0, 15, 0, 65)); // returns tuple
        
        // Act — call the real service method
        int quoteId = await _quoteService.CreateQuoteAsync(dto);
        
        // Assert — verify what happened
        _mockQuoteRepo.Verify(r => r.AddQuoteAsync(It.Is<Quote>(q =>
            q.Status == QuoteStatus.Active &&
            q.FinalPremium == 65 &&
            (q.ExpiryDate - q.CreatedDate).TotalDays >= 29)), Times.Once);
    }
}
```

**Why mock?** Real `QuoteService.CreateQuoteAsync` calls the DB. Mocks let you test business logic without a database, making tests fast (milliseconds) and deterministic.

### 9.3 Integration Tests — `QuoteRepositoryLinqTests` & `ExcelServiceTests`

These use a **real in-memory SQLite database**, so EF Core LINQ queries are actually executed:

```csharp
[SetUp]
public async Task Setup()
{
    _connection = new SqliteConnection("Filename=:memory:");
    await _connection.OpenAsync();  // Must keep connection open!

    var options = new DbContextOptionsBuilder<AppDbContext>()
        .UseSqlite(_connection)
        .Options;

    _context = new AppDbContext(options);
    await _context.Database.EnsureCreatedAsync(); // Creates schema in memory
    _repository = new QuoteRepository(_context);
    await SeedTestDataAsync();
}

[TearDown]
public async Task TearDown()
{
    await _context.DisposeAsync();
    await _connection.CloseAsync();
    await _connection.DisposeAsync();
}
```

**Why keep connection open?** SQLite in-memory databases exist only as long as the connection is open. If you close it, the DB is gone.

### 9.4 Testing Exceptions with FluentAssertions

```csharp
// Testing that a BusinessRuleException is thrown
Func<Task> act = async () => await _quoteService.CreateQuoteAsync(dto);

act.Should()
   .ThrowAsync<BusinessRuleException>()
   .WithMessage("*Duplicate active quote exists*"); // * = wildcard
```

### 9.5 `PremiumCalculatorServiceTests` — Pure unit test (no mocks needed)

```csharp
[Test]
public void CalculatePremium_SeniorPetWithWellnessAndDiscount_AppliesAllAdjustments()
{
    var result = _calculator.CalculatePremium(petAge: 8, wellnessSelected: true, applyDiscount: true);
    // 50 (base) + 20 (senior) + 15 (wellness) - 10 (discount) = 75
    result.FinalPremium.Should().Be(75.00m);
}

[Test]
public void CalculatePremium_HighDiscount_FinalPremiumCannotBeNegative()
{
    // Configure a scenario where discount > premium
    var result = calculator.CalculatePremium(petAge: 2, wellnessSelected: false, applyDiscount: true);
    result.FinalPremium.Should().Be(0.00m); // Math.Max(0, -50) = 0
}
```

---

## 10. Configuration & Settings System

### `appsettings.Development.json`

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=PetInsurance.db"
  },
  "PremiumSettings": {
    "MaxEligibleAge": 15,
    "BasePremium": 100,
    "WellnessAmount": 25,
    "SeniorPetAge": 8,
    "SeniorPetAdjustment": 50,
    "DiscountAmount": 10
  },
  "Jwt": {
    "Key": "PetInsuranceSuperSecretKeyForProject2026",
    "Issuer": "PetInsuranceAPI",
    "Audience": "PetInsuranceUI",
    "ExpiryMinutes": 60
  }
}
```

### How settings flow into code

```
appsettings.json
    → builder.Configuration.GetSection("PremiumSettings")
        → builder.Services.Configure<PremiumSettings>(...)
            → IOptions<PremiumSettings> injected into PremiumCalculatorService
                → _settings.Value.BasePremium used in CalculatePremium()
```

### JWT Setup in `Program.cs`

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,           // checks expiry
            ValidateIssuerSigningKey = true,   // checks signature
            ValidIssuer = jwtSection["Issuer"],
            ValidAudience = jwtSection["Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(key)
        };
    });
```

---

## 11. Common Interview Questions & Answers

### Q: Why did you use the Repository Pattern?

> "The Repository Pattern abstracts the data access layer behind an interface. Services depend on `IQuoteRepository`, not on `AppDbContext` directly. This means:
> 1. We can swap the database (SQLite → SQL Server) without touching any service code.
> 2. In unit tests, we mock `IQuoteRepository` with Moq, so services are tested without a real DB.
> 3. It keeps the business logic clean — services don't write SQL or LINQ queries directly."

### Q: What is async/await and why use it?

> "ASP.NET Core handles concurrent HTTP requests using a thread pool. If a thread does a synchronous DB call, it's blocked — sitting idle — while waiting for the DB. With `async`/`await`, the thread is released back to the pool when it hits an awaitable operation like `ToListAsync()`. When the DB responds, any available thread picks up and continues. This means the server can serve more requests with fewer threads — better scalability."

### Q: What does `Task<T>` represent?

> "It's a promise — it represents work that will complete in the future. `Task<Quote?>` says 'eventually I'll give you a Quote (or null)'. `Task` without `<T>` says 'eventually I'll be done but I won't give you a value'. Controllers and services `await` these tasks instead of blocking."

### Q: Explain `PagedResultDto<T>` — why generic?

> "If I made `PagedResultDto` non-generic, the `Items` list would have to be `List<object>`, and callers would need to cast every item to use its properties. With `PagedResultDto<T>`, when you call `GetQuotesAsync()` you get back `PagedResultDto<QuoteListDto>` — the items are already typed as `QuoteListDto`, so you get `item.QuoteId`, `item.FinalPremium` etc. directly with compile-time safety. The same `PagedResultDto<T>` class could later paginate customers, pets, or anything else."

### Q: Why does the value tuple return type on `CalculatePremium` not need a class?

> "The Premium calculator returns 5 related decimal values. Creating a `PremiumResultDto` class just for this internal service method would be overkill. Named value tuples like `(decimal BasePremium, decimal AgeAdjustment, ...)` are lightweight structs — they live on the stack, no heap allocation, and you access values by name just like a class: `result.FinalPremium`."

### Q: How does the duplicate quote check work?

> "In `HasDuplicateActiveQuoteAsync`, we query for any existing Active quote for the same customer, pet, and identical coverage parameters (same AnnualLimit, Deductible, ReimbursementPct, and Wellness choice). EF Core translates the LINQ `AnyAsync()` call to a SQL `EXISTS(...)` query, which is efficient — it stops scanning as soon as it finds one match."

### Q: How does the Excel import handle column reordering?

> "The `GetColumnMap()` method reads the header row (row 1) and builds a `Dictionary<string, int>` mapping header names to column indices. When reading data rows, `GetCell()` first looks up the column index by header name. If the header isn't found (user removed or renamed a column), it falls back to a hardcoded positional index. The dictionary uses `StringComparer.OrdinalIgnoreCase` so 'Email' and 'email' are treated the same."

### Q: What happens when a business rule is violated?

> "Services throw a `BusinessRuleException` (a custom exception extending `Exception`). Because `GlobalExceptionMiddleware` wraps every request, it catches `BusinessRuleException` specifically and returns a `400 Bad Request` with the error message as JSON. Regular unhandled exceptions become `500 Internal Server Error`. This means controllers and services don't need to return error shapes — they just throw."

### Q: Why `AddScoped` for repositories and services?

> "Scoped lifetime means a new instance is created per HTTP request, and the same instance is shared throughout that request. This is correct for `DbContext` — EF Core's `DbContext` tracks entities within a unit of work (one request). Using `Singleton` for `DbContext` would cause issues with concurrent requests sharing the same context. All services/repositories that depend on `DbContext` must also be Scoped."

### Q: What is deferred execution in LINQ?

> "When you write `_context.Quotes.Where(...).OrderBy(...)`, no SQL is sent to the database yet. You're building an `IQueryable<Quote>` expression tree. The SQL is only generated and executed when you call a terminal operation like `.ToListAsync()`, `.CountAsync()`, `.AnyAsync()`, or `.FirstOrDefaultAsync()`. This is called deferred execution. In `SearchQuotesAsync`, we build the query dynamically by chaining `.Where()` conditions, then call `CountAsync()` (for total count) and `ToListAsync()` (for the page) — two separate SQL queries from one expression."

### Q: How does `ConvertQuoteAsync` enforce the state machine?

> "The `QuoteStatus` enum acts as a state machine. A quote can only be Converted if it's currently Active. Before changing status, we check:
> ```csharp
> if (quote.Status == QuoteStatus.Expired || 
>     quote.Status == QuoteStatus.Cancelled || 
>     quote.Status == QuoteStatus.Converted)
>     throw new BusinessRuleException("Quote cannot be converted.");
> ```
> The same guard pattern applies in `UpdateQuoteAsync`."

### Q: Show me where you use generics in the testing code

> "In `QuoteServiceTests`:
> - `Mock<ICustomerRepository>` — Moq's generic `Mock<T>` creates a mock implementation of the interface T
> - `Options.Create<PremiumSettings>(...)` — creates an `IOptions<T>` wrapper for testing
> - `It.Is<Quote>(q => ...)` — Moq's generic argument matcher
> - `_mockLogger = new Mock<ILogger<QuoteService>>()` — nested generics: `ILogger<T>` where T is `QuoteService`"

---

## 12. Quick Cheat Sheet — Where to Find What

| Concept | File | Line(s) |
|---------|------|---------|
| Premium formula | `PremiumCalculatorService.cs` | 28–53 |
| Duplicate quote check | `QuoteRepository.cs` | 59–78 |
| LINQ search + pagination | `QuoteRepository.cs` | 80–152 |
| Value tuple return type | `IPremiumCalculatorService.cs` | 7–16 |
| Generic `PagedResultDto<T>` | `DTOs/PagedResultDto.cs` | 1–10 |
| Generic `GetVal<T>` | `ExcelService.cs` | 440–451 |
| Column-header driven import | `ExcelService.cs` | 411–425 |
| Tuple deconstruction | `QuoteService.cs` | 170 |
| BusinessRuleException thrown | `QuoteService.cs` | 50,55,62,67,117 |
| GlobalExceptionMiddleware | `Middleware/GlobalExceptionMiddleware.cs` | 19–57 |
| JWT token generation | `JwtService.cs` | 22–42 |
| JWT validation config | `Program.cs` | 75–87 |
| DI registrations | `Program.cs` | 54–70 |
| EF relationships | `AppDbContext.cs` | 23–46 |
| Upsert Customer logic | `QuoteService.cs` | 70–85 |
| 30-day expiry | `QuoteService.cs` | 132 |
| QuoteNumber format | `QuoteService.cs` | 124 |
| Mock setup (unit tests) | `QuoteServiceTests.cs` | 33–57 |
| In-memory SQLite setup | `QuoteRepositoryLinqTests.cs` | 22–48 |
| FluentAssertions exception test | `QuoteServiceTests.cs` | 115–118 |
| Export to byte[] | `ExcelService.cs` | 24–176 |
| Import with ID mapping | `ExcelService.cs` | 178–393 |

---

## Appendix: Key C# Syntax Quick Reference

```csharp
// Null-coalescing
string name = dto.Name ?? string.Empty;   // if null, use ""

// Null-conditional
string? petName = quote.Pet?.PetName;     // if Pet is null, petName is null (no exception)

// Pattern matching
if (quote is null) return NotFound();     // null pattern match
if (customer is not null) { ... }

// String interpolation
QuoteNumber = $"QT-{Guid.NewGuid():N}"[..10];  // range operator [..10] = first 10 chars
// Guid.NewGuid():N → 32 hex chars no dashes, e.g. "a1b2c3d4e5f6..."

// Target-typed new
public List<Pet> Pets { get; set; } = [];   // C#12 collection expression

// Deconstruction
var (quotes, totalCount) = await _repo.SearchQuotesAsync(dto);

// Async lambda for exception testing
Func<Task> act = async () => await _service.CreateQuoteAsync(dto);
act.Should().ThrowAsync<BusinessRuleException>();

// IQueryable deferred execution
var query = _context.Quotes.Where(...); // no SQL yet
int count = await query.CountAsync();   // SQL: SELECT COUNT(*)
var items = await query.ToListAsync();  // SQL: SELECT * ... (separate query)
```

---

*Last updated: October 2026 | Project: PetInsurancePOC | Stack: ASP.NET Core 9, EF Core, SQLite, JWT, ClosedXML, NUnit, Moq*
