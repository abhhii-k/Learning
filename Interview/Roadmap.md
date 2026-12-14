# .NET Interview Roadmap (4 years experience)

Target role: .NET Full-Stack AI Engineer at a Bangalore GCC / product company.
Tracker with tick boxes: https://claude.ai/artifact/6nF2TeXhpaV57cZUzEwF2H
Built 2026-12-14 from Abhi's 18 interview topic areas, plus the topics that were missing.

**How each chapter works:** one chapter per session, interview depth (not too deep), simple technical English,
Employee / Manager / Developer code, interview questions with polished answers, then a short quiz.

**Session budget:** weekdays 45-60 min (1 chapter), weekends 3-4 h (2-3 chapters or a SQL / Azure hands-on lab).
73 chapters: Parts A-E (55) take about 12 weeks, Part G AI engineering (15) about 4 more, then the 3 final-round sessions.

**Status key:** ✅ done · 🔁 quick revision (already learnt, recap + quiz only) · 🟡 partly done · ⬜ new
**➕** = a topic that was not in the original list but is commonly asked.

---

## Part A. C# fundamentals and OOP (25%)

| # | Chapter | Covers | Status |
|---|---|---|---|
| A1 | .NET, CLR, compilation | CLR, IL, JIT, CTS/CLS, managed code | ✅ |
| A2 | Value vs reference, stack vs heap | int vs string, struct vs class, where objects live | ✅ (🔁 recap) |
| A3 | Boxing, unboxing, struct vs class vs record | performance impact, ➕ records, ➕ `init`, ➕ `record struct` | ⬜ |
| A4 | Keywords that interviewers love | ref / out / in / ➕ params, const vs readonly vs ➕ static readonly, var vs dynamic, ➕ `object` | ⬜ |
| A5 | Strings | string immutability, ➕ interning, String vs StringBuilder, ➕ string.Join / interpolation cost | ⬜ |
| A6 | Null handling and pattern matching | int?, nullable reference types, ??, ?., ??=, ➕ `!`, ➕ `is` / switch expressions / pattern matching | ⬜ |
| A7 | OOP pillars revision | encapsulation, inheritance, polymorphism, abstraction, overloading vs overriding, virtual / new / sealed / static class | 🔁 (OOPs guide) |
| A8 | Abstract class vs interface | why interface over abstract class, ➕ default interface methods, explicit implementation | 🔁 (OOPs guide) |
| A9 | ➕ Extension methods, ➕ object class members | ToString / Equals / GetHashCode, == vs Equals | 🔁 (OOPs guide) |
| A10 | Generics and collections | Array, List, Dictionary, HashSet, Queue, Stack, LinkedList, List vs Array, Dictionary vs Hashtable, HashSet vs List, ➕ Big-O | ✅ (🔁 recap) |
| A11 | Collection interfaces | IEnumerable, ICollection, IList, ➕ IReadOnlyList, IQueryable, ➕ `yield return` | 🟡 |
| A12 | Delegates and events | delegate, Action, Func, Predicate, anonymous methods, lambdas, events, closures | 🟡 (Part 2 quiz pending) |
| A13 | LINQ | Where, Select, SelectMany, GroupBy, Join, Any, All, Count, First / FirstOrDefault / Single, OrderBy, deferred vs immediate, IEnumerable vs IQueryable, LINQ to Objects vs LINQ to SQL/EF | ⬜ |
| A14 | Exception handling | try / catch / finally, throw vs throw ex, custom exceptions, ➕ exception filters `when`, ➕ global handling | ⬜ |
| A15 | Garbage collection and IDisposable | managed memory, generations 0/1/2, ➕ LOH, finalizer, Dispose pattern, using / ➕ `await using`, what if Dispose is not called | ⬜ |
| A16 | Async programming | Task, Task&lt;T&gt;, async / await internally (state machine), ConfigureAwait, CancellationToken, deadlocks, Task.Run, why async scales, ➕ Task.WhenAll, ➕ ValueTask, ➕ IAsyncEnumerable | ⬜ |
| A17 | Multithreading | Thread vs Task, Parallel.ForEach vs async, lock / Monitor / Mutex / SemaphoreSlim, ➕ Interlocked, ConcurrentDictionary, ➕ race conditions | ⬜ |

## Part B. ASP.NET Core and Web APIs (25%)

| # | Chapter | Covers | Status |
|---|---|---|---|
| B1 | ➕ Web basics | HTTP request/response, headers, ➕ what happens when you call an API endpoint | ⬜ |
| B2 | Program.cs and the request lifecycle | ➕ Kestrel, host, middleware, request pipeline, middleware order, Use / Run / Map, custom middleware | ⬜ |
| B3 | Dependency Injection | constructor injection, Singleton / Scoped / Transient, scoped vs singleton, ➕ captive dependency, ➕ keyed services | 🔁 (OOPs ch 22) + new parts |
| B4 | Routing, controllers, ➕ minimal APIs | attribute routing, model binding, model validation, ➕ ProblemDetails | ⬜ |
| B5 | Filters | action / exception / authorization / result filters, filters vs middleware | ⬜ |
| B6 | Configuration and logging | appsettings.json, environments, ➕ Options pattern, ➕ user secrets, ILogger, ➕ structured logging (Serilog) | ⬜ |
| B7 | Authentication and authorization | authN vs authZ, JWT (structure, validation), OAuth 2.0 / ➕ OpenID Connect basics, roles vs ➕ policies, ➕ Entra ID | ⬜ |
| B8 | REST API design | REST, HTTP methods, ➕ idempotency, status codes, Swagger / OpenAPI, versioning, pagination, CORS | ⬜ |
| B9 | Caching and rate limiting | in-memory cache, ➕ distributed cache / Redis, ➕ output caching, response compression, rate limiting | ⬜ |
| B10 | ➕ Resilience and health | ➕ HttpClientFactory, ➕ Polly retry / circuit breaker, ➕ health checks, ➕ BackgroundService | ⬜ |
| B11 | ➕ Unit and integration testing | ➕ xUnit, ➕ Moq, ➕ WebApplicationFactory, what to test | ⬜ |
| B12 | Performance scenarios | how to optimize a slow API, memory leaks, async APIs, pagination, StringBuilder, connection pooling, ➕ profiling | ⬜ |

## Part C. SQL, Dapper, EF Core (20%)

SQL is taught from the basics, because it is the weakest area.

| # | Chapter | Covers | Status |
|---|---|---|---|
| C1 | ➕ SQL basics | SELECT, WHERE, ORDER BY, ➕ NULL rules, ➕ query execution order | ⬜ |
| C2 | Joins | INNER, LEFT, RIGHT, FULL, ➕ CROSS, ➕ self join | ⬜ |
| C3 | GROUP BY and HAVING | aggregates, WHERE vs HAVING, ➕ subqueries, ➕ EXISTS vs IN | ⬜ |
| C4 | CTEs and window functions | CTE, ➕ recursive CTE, ROW_NUMBER / RANK / DENSE_RANK, ➕ LAG / LEAD, ➕ "Nth highest salary" | ⬜ |
| C5 | Temp tables, views, stored procedures | temp table vs ➕ table variable, views, stored procedures, ➕ functions | ⬜ |
| C6 | Indexes and execution plans | clustered vs non-clustered, ➕ covering index, ➕ seek vs scan, ➕ reading an execution plan | ⬜ |
| C7 | Transactions and concurrency | ACID, transactions, isolation levels, locks, deadlocks | ⬜ |
| C8 | Dapper | why Dapper, Dapper vs EF Core, parameterized queries, SQL injection prevention, ➕ multi-mapping | ⬜ |
| C9 | EF Core basics | ➕ DbContext, ➕ migrations, ➕ relationships, CRUD | ⬜ |
| C10 | EF Core loading and tracking | tracking vs no tracking, lazy / eager / explicit loading, ➕ N+1 problem, ➕ concurrency tokens | ⬜ |
| C11 | Repository and Unit of Work | repository pattern, unit of work, ➕ is it needed with EF Core? | ⬜ |

## Part D. Azure and DevOps (20%)

| # | Chapter | Covers | Status |
|---|---|---|---|
| D1 | ➕ Git | ➕ branching, ➕ merge vs rebase, ➕ pull requests, ➕ resolving conflicts | ⬜ |
| D2 | Azure basics and compute | ➕ subscriptions / resource groups, App Service, Azure VM, ➕ when to use which | ⬜ |
| D3 | Azure data | Azure SQL, Azure Storage (Blob / Queue / Table) | ⬜ |
| D4 | Security | Key Vault, ➕ Managed Identity, ➕ Entra ID app registrations | ⬜ |
| D5 | Azure Functions and messaging | Functions (triggers, bindings), ➕ Service Bus vs Storage Queue vs Event Grid | ⬜ |
| D6 | ➕ Monitoring | ➕ Application Insights, ➕ logs / KQL basics, how to debug production issues | ⬜ |
| D7 | Docker | Dockerfile, ➕ multi-stage builds, ➕ docker compose, Azure Container Registry | ⬜ |
| D8 | AKS basics | pods, deployments, services, when AKS vs App Service | ⬜ |
| D9 | CI/CD with Azure DevOps | YAML pipelines, build and release, stages, environments, approvals, ➕ variable groups; "explain the pipeline you built" | ⬜ |
| D10 | Infrastructure as Code | Terraform vs Bicep vs ARM templates | ⬜ |

## Part E. Design patterns and system design (10%)

| # | Chapter | Covers | Status |
|---|---|---|---|
| E1 | SOLID revision | all five with examples | 🔁 (OOPs guide ch 21) |
| E2 | Creational patterns | Singleton, Factory, Builder | ⬜ |
| E3 | Behavioural and structural | Strategy, ➕ Decorator, ➕ Mediator, Repository, DI as a pattern | ⬜ |
| E4 | CQRS basics | CQRS, ➕ MediatR, ➕ when it is overkill | ⬜ |
| E5 | ➕ System design basics | ➕ monolith vs microservices, ➕ horizontal scaling, ➕ load balancer, caching, queues | ⬜ |

## Part G. AI engineering: GenAI, RAG, agents, MCP

Not in the original 25/25/20/20/10 split. It runs in Months 3-5 of the main plan, after Parts A-E,
and every chapter feeds the capstone "Enterprise Knowledge Assistant".

| # | Chapter | Covers | Status |
|---|---|---|---|
| G1 | LLM basics | tokens, context window, temperature, top-p, model choice, Azure OpenAI in Microsoft Foundry | ⬜ |
| G2 | Prompt engineering | system prompts, few-shot, chain of thought, structured output (JSON schema) | ⬜ |
| G3 | Calling LLMs from .NET | Microsoft.Extensions.AI `IChatClient`, chat history, streaming to Angular | ⬜ |
| G4 | Tool / function calling | how tool calls work, `AIFunction`, letting the model call your C# code | ⬜ |
| G5 | Embeddings and vector search | embeddings, cosine similarity, vector stores, Microsoft.Extensions.VectorData | ⬜ |
| G6 | RAG fundamentals | chunking, retrieval, grounding, citations, reducing hallucinations | ⬜ |
| G7 | Azure AI Search | indexes, indexers, hybrid search (keyword + vector), semantic ranker | ⬜ |
| G8 | Advanced RAG | query rewriting, reranking, chunk size trade-offs, when RAG fails | ⬜ |
| G9 | AI agents | Microsoft Agent Framework, planning, memory, multi-agent workflows | ⬜ |
| G10 | MCP (Model Context Protocol) | hosts, clients, servers, tools / resources / prompts, build an MCP server in C# | ⬜ |
| G11 | Evaluating AI apps | groundedness, relevance, LLM-as-judge, test sets in the CI pipeline | ⬜ |
| G12 | Responsible AI and security | content safety, prompt injection, jailbreaks, PII, Entra ID doc-level security | ⬜ |
| G13 | Production AI | token cost, latency, caching, rate limits, fallback models, App Insights tracing | ⬜ |
| G14 | Python basics for AI engineers | enough Python to read AI samples and notebooks | ⬜ |
| G15 | AI system design | design a RAG chatbot / the Enterprise Knowledge Assistant end to end | ⬜ |

## Part F. Final interview round

| # | Chapter | Covers |
|---|---|---|
| F1 | Rapid-fire question bank | the 19 "frequently asked" questions below, each with a 60-second answer |
| F2 | Project story | "explain your project", "explain the CI/CD pipeline you built", "Azure services you have used" |
| F3 | Mock interviews | one per Part, scored honestly |

### Frequently asked questions, mapped to chapters

| Question | Chapter |
|---|---|
| Explain the .NET request lifecycle | B2 |
| What happens when you call an API endpoint? | B1, B2 |
| Explain middleware execution order | B2 |
| What is Dependency Injection? | B3 |
| Explain async/await internally | A16 |
| Difference between Task and Thread | A16, A17 |
| IEnumerable vs IQueryable | A11, A13 |
| Interface vs abstract class | A8 |
| Singleton vs Scoped vs Transient | B3 |
| Why use `using`? | A15 |
| What is garbage collection? | A15 |
| Explain SOLID with examples | E1 |
| What is JWT? | B7 |
| Authentication vs authorization | B7 |
| How do you optimize a slow API? | B12 |
| Explain SQL indexes | C6 |
| How do you debug production issues? | D6 |
| Explain the CI/CD pipeline you built | D9, F2 |
| What Azure services have you worked with? | D2-D5, F2 |
| What is RAG and why use it? | G6 |
| How do you reduce hallucinations? | G6, G11 |
| Embeddings vs keyword search, what is hybrid search? | G5, G7 |
| How does tool calling work? | G4 |
| What is MCP? | G10 |
| How do you protect an LLM app from prompt injection? | G12 |
| How do you control LLM cost and latency? | G13 |
| Design a RAG chatbot for company documents | G15 |

---

## Suggested weekly rhythm

- **Mon-Fri:** one chapter a day. Alternate C# / ASP.NET Core days with SQL days so SQL keeps moving.
- **Sat-Sun:** one Azure / DevOps chapter with a hands-on lab, plus a 🔁 revision chapter and a mini mock.
- Part G (GenAI, RAG, agents, MCP) starts after Parts A-E and feeds the capstone "Enterprise Knowledge Assistant".
