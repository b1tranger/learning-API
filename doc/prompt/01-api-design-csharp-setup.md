# 01 - API design in C#: setup

## Turn 1 (2026-12-28)

### User prompt

Help me with learning API Design in C# in this folder. I am currently reading:

- https://roadmap.sh/api-design
- https://www.geeksforgeeks.org/blogs/api-design-roadmap/

Add these resources to `README.md` if not already present. Create `AGENTS.md` and `CLAUDE.md` with instructions to:

- append a summary of the conversation (user prompt, final response, files edited or commands run) to a file under `doc/prompt/` after each turn
- use a separate archive file for each new conversation
- use a numeric sequence prefix (`01-...`, `02-...`) for the archives

### Assistant response (summary)

- Both links were already in `README.md`, so it was left unchanged.
- Created `AGENTS.md` with the archive rules. `CLAUDE.md` imports it, so the rules live in one place.
- No .NET SDK is installed on this machine (only the 8.0 and 9.0 runtimes), so C# projects cannot be built yet. Suggested installing the .NET 10 SDK.
- Suggested learning order, built around one small bookstore API in ASP.NET Core:
  1. HTTP basics and a first endpoint
  2. Resource design and CRUD
  3. Validation and error responses
  4. Pagination, filtering and versioning
  5. OpenAPI documentation
  6. Authentication and authorization
  7. Testing, caching and rate limiting
- Offered to start with lesson 1.

### Files edited

- Created `AGENTS.md`, `CLAUDE.md`, `doc/prompt/01-api-design-csharp-setup.md`

### Commands run

- `git ls-files`, `git status`, directory listings, `dotnet --list-sdks`, `dotnet --info` (all read-only)
