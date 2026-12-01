# Indx

**Indx** is a search server you host yourself: upload JSON, choose how each field is searched, and get search as you type with typo tolerance, filters, statistics and an assistant, all run from one console your whole team can use. It is built on Indx 6, a search engine that finds what people mean when they type it badly, without stemmers or per-language setup.

<img width="1200" alt="A tour of the Indx console" src="https://github.com/indxSearch/Indx/raw/main/docs/images/tour.gif" />

**[Try the live demo](https://www.indx.co)**

---

## Get started

```bash
git clone https://github.com/indxSearch/Indx
cd Indx
dotnet run
```

Open `https://localhost:5001`. The first visit creates your admin account and team in under a minute; the databases are SQLite files created for you. Choose **Start from a demo** for 25,000 films to search straight away.

Requires the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). It runs on any host with .NET 10, a persistent disk and a long-lived process, and is ready for Azure App Service.

---

## In the console

<table>
<tr>
<td width="50%" valign="top"><img src="https://github.com/indxSearch/Indx/raw/main/docs/images/console-search-preview.png" alt="Search preview: a misspelled director finds his films, with facets beside them"><br><b>Search preview</b><br><sub>Search your data the way your visitors will: "spielbreg" still finds Spielberg's films.</sub></td>
<td width="50%" valign="top"><img src="https://github.com/indxSearch/Indx/raw/main/docs/images/console-filter-panels.png" alt="Filter panels: a field opened with its panel drawn from the data"><br><b>Filter panels</b><br><sub>Choose the filters your site shows and how each is drawn, and see them with your own data. <a href="https://github.com/indxSearch/intrface">intrface</a> draws them on your site as set here.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="https://github.com/indxSearch/Indx/raw/main/docs/images/console-statistics.png" alt="The Statistics section: searches over a month, top queries and top documents"><br><b>Statistics</b><br><sub>What people search for, which results they choose, and the misspelled searches Indx still answered.</sub></td>
<td width="50%" valign="top"><img src="https://github.com/indxSearch/Indx/raw/main/docs/images/console-statistics-journeys.png" alt="Journeys from a search to chosen results and conversions"><br><b>Journeys</b><br><sub>How visits go on from a search: to a result, a conversion, or another search.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="https://github.com/indxSearch/Indx/raw/main/docs/images/console-field-configuration.png" alt="Field configuration with word and pattern matching per field"><br><b>Field configuration</b><br><sub>Choose per field how it is searched: by its words, inside them, or both, with its own typo tolerance and weight.</sub></td>
<td width="50%" valign="top"><img src="https://github.com/indxSearch/Indx/raw/main/docs/images/console-records-report.png" alt="The records scan report"><br><b>Records</b><br><sub>Browse every record, and a scan that finds the ones missing a searched field before a visitor does.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="https://github.com/indxSearch/Indx/raw/main/docs/images/console-boost-rules.png" alt="Boost rules with conditions and strengths"><br><b>Boost and bury rules</b><br><sub>Lift or lower records by their fields, on a schedule if you like.</sub></td>
<td width="50%" valign="top"><img src="https://github.com/indxSearch/Indx/raw/main/docs/images/console-synonyms.png" alt="The synonym list"><br><b>Synonyms</b><br><sub>Words your visitors use for the words in your records.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="https://github.com/indxSearch/Indx/raw/main/docs/images/console-categories.png" alt="The category tree"><br><b>Categories</b><br><sub>Your category paths as a tree.</sub></td>
<td width="50%" valign="top"><img src="https://github.com/indxSearch/Indx/raw/main/docs/images/admin-monitor.png" alt="The admin monitor"><br><b>The server at work</b><br><sub>What the server has been doing, for its admins.</sub></td>
</tr>
</table>

**Also in the server**

- **Search or ask**: a question typed into the search field is answered from your records.
- **Observr** learns from what visitors do and suggests what to change; you say yes or no.
- **Teams** with roles, and datasets that belong to them.
- **Live data**: insert, update and delete with the index kept in sync; replace a whole dataset without downtime.
- **An HTTP API** with scoped API keys, documented at `/swagger`, and an **MCP server** at `/mcp` for AI agents.
- **Fast**: a search answers in a fraction of a millisecond ([benchmarks](https://github.com/indxSearch/indx-benchmarks)).

---

## Add search to your site

[**intrface**](https://github.com/indxSearch/intrface) is the search interface for Indx: the field, filters whose counts follow every keystroke, highlights, pages, and the first page rendered on the server, in your site's own look.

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

The same engine as a C# class library, with no server involved: [`IndxSearchLib`](https://www.nuget.org/packages/IndxSearchLib) on NuGet.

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

Free for production use, commercial included; a [free registration](https://license.indx.co) lifts the 100,000-record limit.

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
