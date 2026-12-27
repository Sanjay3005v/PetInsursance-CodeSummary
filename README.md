# PetInsursance-CodeSummary

A documentation and presentation reference repository for the **Pet Insurance POC** (`PetInsurancePOC`) project.

> **Note:** This repository contains the written presentation guide and codebase reference materials (in Markdown, Word, and JSON metadata formats) rather than the runnable `PetInsurancePOC` source code itself.

---

## Repository Structure

```text
PetInsursance-CodeSummary/
├── PetInsurance_Presentation_Guide.md               # Full presentation guide & codebase reference
├── PetInsurance_Presentation_Guide.docx             # Microsoft Word version of the guide
└── PetInsurance_Presentation_Guide.md.metadata.json # Summary metadata for the Markdown guide
```

---

## Documented Tech Stack

While this repository itself consists of documentation files (`.md`, `.docx`, `.json`), `PetInsurance_Presentation_Guide.md` documents the following stack for the `PetInsurancePOC` backend REST API:

| Layer | Technology |
|-------|-----------|
| Framework | ASP.NET Core 9 Web API |
| ORM | Entity Framework Core (Code-First) |
| Database | SQLite |
| Authentication | JWT Bearer Tokens |
| Password Hashing | BCrypt.Net |
| Excel Import / Export | ClosedXML |
| Testing | NUnit, Moq, FluentAssertions |

---

## Topics Covered

`PetInsurance_Presentation_Guide.md` is organized into 12 main sections and an appendix:

1. **Project Overview & Story** — Summary of the quote management REST API and end-to-end quote lifecycle.
2. **Architecture & Folder Structure** — Layered architecture (`Controller -> Service -> Repository -> DbContext -> SQLite`) across `PetInsurance/` and `PetInsuranceTests/`.
3. **Data Models & Relationships** — Entity definitions (`AppUser`, `Customer`, `Pet`, `Quote`, `QuoteCoverage`, `QuoteStatus`) and EF Core Fluent API relationships in `AppDbContext`.
4. **API Endpoints — Full Reference** — Routes for Auth (`/api/auth/register`, `/api/auth/login`), Quotes (`/api/quotes`, `/api/quotes/{id}`, `convert`, `recalculate`), and Excel (`/api/excel/quotes/import`, `/api/excel/quotes/export`).
5. **Complete Workflow Walkthrough** — Step-by-step trace of `QuoteService.CreateQuoteAsync()` and the `PremiumCalculatorService` formula.
6. **C# Concepts Deep Dive** — Explanations of `async`/`await`, `Task<T>`, generics (`PagedResultDto<T>`, `GetVal<T>`), value tuples, and `IOptions<T>`.
7. **Design Patterns Used** — Repository, Service Layer, Dependency Injection (`AddScoped`), Options, and `GlobalExceptionMiddleware`.
8. **Key Code Explained Line-by-Line** — Annotated explanations of core implementation blocks.
9. **Testing Strategy** — Unit tests using Moq and FluentAssertions (`QuoteServiceTests`) and integration/LINQ tests using in-memory SQLite (`ExcelServiceTests`, `QuoteRepositoryLinqTests`).
10. **Configuration & Settings System** — `PremiumSettings` configuration structure (`appsettings.Development.json`).
11. **Common Interview Questions & Answers** — 13 technical Q&A pairs covering middleware, DI lifetimes, LINQ deferred execution, state transitions, and testing.
12. **Quick Cheat Sheet & Appendix** — Concept-to-file/line mapping table and a C# syntax quick reference.

---

## Usage

Because this repository contains reference documents only (no build files, package manifests, or runnable entry points):

- **Markdown:** Open [PetInsurance_Presentation_Guide.md](./PetInsurance_Presentation_Guide.md) directly on GitHub or in any Markdown viewer.
- **Word Document:** Download and open `PetInsurance_Presentation_Guide.docx` in Microsoft Word, LibreOffice Writer, or another `.docx`-compatible editor.
