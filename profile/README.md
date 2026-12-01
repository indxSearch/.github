# Indx

**Indx** is a search engine for JSON data, built for search as you type. The median search answers in a tenth to a fifth of a millisecond, and with typos in about one, on public datasets measured against Elasticsearch, Solr, Typesense and Meilisearch ([run the benchmarks yourself](https://github.com/indxSearch/indx-benchmarks)).

It finds what people mean when they type it badly: exact matches first, typos right behind, compound words found by their parts, all without stemmers or per-language setup. Run it as a server with a console your whole team can use, or embed the library in your .NET application.

<img width="1200" alt="A tour of the Indx console: the dataset list, status, search statistics and journeys, field configuration, the records browser and its scan report, categories, query parameters, boost rules, synonyms, and the admin views" src="https://github.com/indxSearch/Indx/raw/main/docs/images/tour.gif" />

**[Try the live demo](https://www.indx.co)**

---

## Run the server

[**Indx**](https://github.com/indxSearch/Indx) is a complete search server you host yourself.

```bash
git clone https://github.com/indxSearch/Indx
cd Indx
dotnet run
```

Open `https://localhost:5001`. The first visit creates your admin account and team, and takes under a minute. There is nothing else to set up: the databases are SQLite files created for you. To try it on real data, choose **Start from a demo** and get 25,000 films to search.

Requires the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). It runs on any host with .NET 10, a persistent disk and a long-lived process, and is ready for Azure App Service.

**What you get**

- **A console** for teams and datasets: field configuration, search preview, filter panels, boost and bury rules, synonyms, categories, and a records browser that finds the records missing a searched field
- **Search or ask**: a question typed into the search field is answered from your own records
- **Statistics** on what people search for, what they choose and how their visit goes on, and **Observr**, which learns from that and suggests what to change
- **An HTTP API** with scoped API keys, documented at `/swagger`
- **An MCP server** at `/mcp`, so AI agents search your data directly
- **Live data**: insert, update and delete with the index kept in sync, and rebuilds without downtime
- **Relevance you control**: exact and typo-tolerant matching per field, exact search for codes and names, filters, facets, vector and hybrid search

---

## Add search to your site

[**intrface**](https://github.com/indxSearch/intrface) is the search interface for Indx: the field, filters whose counts follow every keystroke, highlights, pages, and the first page rendered on the server. Its components take your site's own look.

```bash
npm install @indxsearch/intrface
```

```tsx
<SearchProvider url="https://localhost:5001" preAuthenticatedToken={searchKey} team="my-team" dataset="films">
  <SearchInput />
  <ValueFilterPanel field="genres" label="Genre" />
  <SearchResults<Film> fields={['title', 'year']}>
    {(film, { result }) => <h3><Highlight result={result} field="title" /> {film.year}</h3>}
  </SearchResults>
</SearchProvider>
```

---

## Or embed the library

The same engine as a C# class library, with no server involved.

```csharp
using Indx.Api;

var engine = new SearchEngine();
using var json = File.OpenRead("movies.json");
engine.Init(json);

var title = engine.GetField("title")!;
title.WordMatching = true;                            // by its words, typos included
title.PatternMatching = PatternMatchingSetup.Default; // and inside them

json.Position = 0;
engine.Load(json);
engine.Index();

var result = engine.Search(new Query("matrx", 10));
```

[`IndxSearchLib`](https://www.nuget.org/packages/IndxSearchLib) on NuGet: `dotnet add package IndxSearchLib`. Free for production use, commercial included; a [free registration](https://license.indx.co) lifts the 100,000-record limit.

---

## Documentation and tooling

- **[Documentation](https://v6.docs.indx.co)**: guides, the C# and HTTP references, and how-tos.
- **[Agent skill](https://github.com/indxSearch/skill-indx-search)** teaches your coding agent Indx, from integration to search UX:
  ```bash
  npx skills add indxSearch/skill-indx-search
  ```

## Repositories

| Repository | What it is |
|---|---|
| **[Indx](https://github.com/indxSearch/Indx)** | The search server: console, HTTP API, MCP, statistics, teams. Source available. |
| **[intrface](https://github.com/indxSearch/intrface)** | Search interfaces for Indx: React components, hooks and a framework-free core. Apache-2.0. |
| **[skill-indx-search](https://github.com/indxSearch/skill-indx-search)** | The agent skill for Indx. |
| **[indx-benchmarks](https://github.com/indxSearch/indx-benchmarks)** | Indx against other search engines on public datasets. |
| **[indx-pixl](https://github.com/indxSearch/indx-pixl)** | Pixel icons for React. |

---

### Learn more

- https://indx.co
- https://v6.docs.indx.co
