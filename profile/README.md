<div align="center">

# One Lab

We study the trading-card market and build Cardinal, a market data terminal for graded cards and sealed products.

</div>

## Cardinal

Find exact cards, grades, and sealed products, compare daily prices and historical charts, and follow completed sales from traditional and onchain marketplaces. Cardinal also brings together watchlists, portfolios, a release calendar, market news, and an AI research assistant.

<p>
  <a href="https://cardinal.onelab.im/"><img alt="Cardinal" src="https://img.shields.io/badge/Cardinal-6C47FF?style=flat-square"></a>
</p>

The [pricing API](https://onelab.im/cardinal/docs) offers keyless access to catalog lookup, current reference prices, historical series, and downloads.

## Tech Stack

<p>
  <a href="https://svelte.dev/"><img alt="Svelte 5" src="https://img.shields.io/badge/Svelte_5-D83400?style=flat-square&amp;logo=svelte&amp;logoColor=white"></a>
  <a href="https://svelte.dev/docs/kit"><img alt="SvelteKit" src="https://img.shields.io/badge/SvelteKit-D83400?style=flat-square&amp;logo=svelte&amp;logoColor=white"></a>
  <a href="https://www.typescriptlang.org/"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-206ACA?style=flat-square&amp;logo=typescript&amp;logoColor=white"></a>
  <a href="https://bun.com/"><img alt="Bun" src="https://img.shields.io/badge/Bun-9C3BAE?style=flat-square&amp;logo=bun&amp;logoColor=white"></a>
  <a href="https://www.rust-lang.org/"><img alt="Rust" src="https://img.shields.io/badge/Rust-BC401D?style=flat-square&amp;logo=rust&amp;logoColor=white"></a>
  <a href="https://docs.rs/axum/"><img alt="Axum" src="https://img.shields.io/badge/Axum-A93173?style=flat-square"></a>
  <a href="https://orm.drizzle.team/"><img alt="Drizzle" src="https://img.shields.io/badge/Drizzle-427500?style=flat-square&amp;logo=drizzle&amp;logoColor=white"></a>
  <a href="https://www.postgresql.org/"><img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-2367BE?style=flat-square&amp;logo=postgresql&amp;logoColor=white"></a>
  <a href="https://www.tinybird.co/"><img alt="Tinybird" src="https://img.shields.io/badge/Tinybird-007D68?style=flat-square"></a>
  <a href="https://vercel.com/"><img alt="Vercel" src="https://img.shields.io/badge/Vercel-354CC9?style=flat-square&amp;logo=vercel&amp;logoColor=white"></a>
  <a href="https://railway.com/"><img alt="Railway" src="https://img.shields.io/badge/Railway-6C47FF?style=flat-square&amp;logo=railway&amp;logoColor=white"></a>
  <a href="https://ai-sdk.dev/"><img alt="AI SDK" src="https://img.shields.io/badge/AI_SDK-9B39CB?style=flat-square"></a>
</p>

Cardinal runs on **SvelteKit, Svelte 5, TypeScript, and Bun** on Vercel. Better Auth and Drizzle handle sign-in and user data with PostgreSQL. Lightweight Charts renders price history, and the AI SDK streams research through OpenRouter.

**Data Engine** runs Rust services on Railway with Axum and Tokio. It matches marketplace data to the catalog, stores catalog and editorial records in PostgreSQL through Toasty, and serves sales and daily prices as separate datasets in Tinybird. Hugging Face stores the source archive.

## Open Source Projects

| Project | What we're building | Links |
| --- | --- | --- |
| **Sixpack** | A local-first Rust database with human-readable storage and a typed, SQL-free API. | [GitHub](https://github.com/onelabresearch/sixpack) · [File format](https://github.com/onelabresearch/sixpack/blob/main/packages/docs/file-format.md) |
| **Astryx Notebooks** | A local-first notebook prototype that combines executable TypeScript with Markdown, HTML, CSS, and JSON cells. | [GitHub](https://github.com/onelabresearch/astryx) · [Notebook format](https://github.com/onelabresearch/astryx/blob/main/FORMAT.md) |
| **Rustvex** | A design for a Rust-native document database on PostgreSQL, with typed queries and realtime subscriptions. | [GitHub](https://github.com/onelabresearch/rustvex) · [Architecture](https://github.com/onelabresearch/rustvex/blob/main/ARCHITECTURE.md) |
| **Mog** | An AI agent toolkit for marketing research, content, and campaign workflows. | [GitHub](https://github.com/onelabresearch/mog) · [Website](https://mog2.vercel.app/) |
| **Chui** | A retro instant messenger for the terminal. | [GitHub](https://github.com/onelabresearch/chui) |
