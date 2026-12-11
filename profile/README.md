<div align="center">

# One Lab

We study the trading-card market and build Cardinal, a market data terminal for graded cards and sealed products.

</div>

<p align="center">
  <a href="https://cardinal.onelab.im/"><img alt="Open Cardinal" src="https://img.shields.io/badge/Open_Cardinal-A52A38?style=for-the-badge"></a>
  <a href="https://onelab.im/cardinal/docs"><img alt="Pricing API docs" src="https://img.shields.io/badge/Pricing_API_Docs-30363D?style=for-the-badge"></a>
  <a href="https://onelab.im/"><img alt="One Lab website" src="https://img.shields.io/badge/One_Lab-30363D?style=for-the-badge"></a>
</p>

## Cardinal

Look up an exact card, grade, or sealed product, compare daily reference prices and price history, and follow a live feed of completed sales from traditional and onchain marketplaces. Cardinal also brings together watchlists, portfolios, release calendars, market news, and an AI assistant for card research.

The public pricing API gives developers keyless access to catalog lookup, current reference prices, historical series, and downloads.

## How Cardinal is built

**Application.** SvelteKit, Svelte, TypeScript, and Bun power the terminal and its user API on Vercel. Better Auth handles sign-in, Drizzle persists accounts, watchlists, and portfolios in PostgreSQL, and Lightweight Charts renders price histories.

<p>
  <a href="https://svelte.dev/docs/kit"><img alt="SvelteKit" src="https://img.shields.io/badge/SvelteKit-AD2A00?style=flat-square&amp;logo=svelte&amp;logoColor=white"></a>
  <a href="https://svelte.dev/"><img alt="Svelte 5" src="https://img.shields.io/badge/Svelte-5-AD2A00?style=flat-square&amp;logo=svelte&amp;logoColor=white"></a>
  <a href="https://www.typescriptlang.org/"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-245B99?style=flat-square&amp;logo=typescript&amp;logoColor=white"></a>
  <a href="https://bun.com/"><img alt="Bun" src="https://img.shields.io/badge/Bun-30363D?style=flat-square&amp;logo=bun&amp;logoColor=white"></a>
  <a href="https://better-auth.com/"><img alt="Better Auth" src="https://img.shields.io/badge/Better_Auth-30363D?style=flat-square"></a>
  <a href="https://orm.drizzle.team/"><img alt="Drizzle" src="https://img.shields.io/badge/Drizzle-30363D?style=flat-square&amp;logo=drizzle&amp;logoColor=C5F74F"></a>
  <a href="https://vercel.com/"><img alt="Vercel" src="https://img.shields.io/badge/Vercel-30363D?style=flat-square&amp;logo=vercel&amp;logoColor=white"></a>
</p>

**Data Engine.** Rust services run on Railway with Tokio for async work and Axum for HTTP. Data Engine collects marketplace data, matches it to the catalog, and serves it to Cardinal. Toasty manages catalog and editorial records in PostgreSQL. Tinybird serves completed sales and daily price series as separate datasets, and Hugging Face archives original source records.

<p>
  <a href="https://www.rust-lang.org/"><img alt="Rust" src="https://img.shields.io/badge/Rust-30363D?style=flat-square&amp;logo=rust&amp;logoColor=white"></a>
  <a href="https://docs.rs/axum/"><img alt="Axum" src="https://img.shields.io/badge/Axum-30363D?style=flat-square"></a>
  <a href="https://tokio.rs/"><img alt="Tokio" src="https://img.shields.io/badge/Tokio-30363D?style=flat-square"></a>
  <a href="https://github.com/tokio-rs/toasty"><img alt="Toasty" src="https://img.shields.io/badge/Toasty-30363D?style=flat-square"></a>
  <a href="https://www.postgresql.org/"><img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-315980?style=flat-square&amp;logo=postgresql&amp;logoColor=white"></a>
  <a href="https://www.tinybird.co/"><img alt="Tinybird" src="https://img.shields.io/badge/Tinybird-30363D?style=flat-square"></a>
  <a href="https://railway.com/"><img alt="Railway" src="https://img.shields.io/badge/Railway-30363D?style=flat-square&amp;logo=railway&amp;logoColor=white"></a>
  <a href="https://huggingface.co/docs/hub/datasets-overview"><img alt="Hugging Face" src="https://img.shields.io/badge/Hugging_Face-30363D?style=flat-square&amp;logo=huggingface&amp;logoColor=FFD21E"></a>
</p>

**AI research.** The AI SDK streams answers and runs typed tools for catalog, price, and sales lookups. OpenRouter connects the assistant to its models.

<p>
  <a href="https://ai-sdk.dev/"><img alt="AI SDK" src="https://img.shields.io/badge/AI_SDK-30363D?style=flat-square&amp;logo=vercel&amp;logoColor=white"></a>
  <a href="https://openrouter.ai/"><img alt="OpenRouter" src="https://img.shields.io/badge/OpenRouter-30363D?style=flat-square"></a>
</p>

## Public projects

| Project | What we're building | Links |
| --- | --- | --- |
| **Sixpack** | A local-first Rust database with human-readable storage and a typed, SQL-free API. | [GitHub](https://github.com/onelabresearch/sixpack) · [File format](https://github.com/onelabresearch/sixpack/blob/main/packages/docs/file-format.md) |
| **Astryx Notebooks** | A local-first notebook prototype that combines executable TypeScript with Markdown, HTML, CSS, and JSON cells. | [GitHub](https://github.com/onelabresearch/astryx) · [Notebook format](https://github.com/onelabresearch/astryx/blob/main/FORMAT.md) |
| **Rustvex** | A design for a Rust-native document database on PostgreSQL, with typed queries and realtime subscriptions. | [GitHub](https://github.com/onelabresearch/rustvex) · [Architecture](https://github.com/onelabresearch/rustvex/blob/main/ARCHITECTURE.md) |
| **Mog** | An AI agent toolkit for marketing research, content, and campaign workflows. | [GitHub](https://github.com/onelabresearch/mog) · [Website](https://mog2.vercel.app/) |
| **Chui** | A retro instant messenger for the terminal. | [GitHub](https://github.com/onelabresearch/chui) |
