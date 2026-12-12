<div align="center">

# One Lab

Market data for collectibles.

</div>

## Cardinal

**Cardinal is a market data and research terminal for collectors and dealers, starting with graded Pokémon and sports cards.** It also supports sealed products where data is available.

Search for an exact printing and grade, then see its daily price history alongside completed sales matched across traditional and onchain marketplaces, including sales of tokenized physical cards from Collector Crypt on Solana. Price Check shows reference prices and recent sales by venue for the grade you select. The terminal also brings together the live sales tape, watchlists, market news, and release calendars.

Ask Cardinal AI about a specific card and get an interactive price chart alongside matching sales. Apps and agents can use the keyless pricing API to find the same card or sealed product and retrieve its latest reference price or download its history.

<p>
  <a href="https://cardinal.onelab.im/"><img alt="Cardinal" src="https://img.shields.io/badge/Cardinal-6C47FF?style=flat-square"></a>
</p>

[Product overview](https://onelab.im/c) · [Why Cardinal](https://onelab.im/cardinal/why) · [Pricing API](https://onelab.im/cardinal/docs)

## Tech Stack

<p>
  <a href="https://svelte.dev/"><img alt="Svelte 5" src="https://img.shields.io/badge/Svelte_5-D83400?style=flat-square&amp;logo=svelte&amp;logoColor=white"></a>
  <a href="https://svelte.dev/docs/kit"><img alt="SvelteKit" src="https://img.shields.io/badge/SvelteKit-D83400?style=flat-square&amp;logo=svelte&amp;logoColor=white"></a>
  <a href="https://www.typescriptlang.org/"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-206ACA?style=flat-square&amp;logo=typescript&amp;logoColor=white"></a>
  <a href="https://bun.com/"><img alt="Bun" src="https://img.shields.io/badge/Bun-9C3BAE?style=flat-square&amp;logo=bun&amp;logoColor=white"></a>
  <a href="https://www.rust-lang.org/"><img alt="Rust" src="https://img.shields.io/badge/Rust-BC401D?style=flat-square&amp;logo=rust&amp;logoColor=white"></a>
  <a href="https://planetscale.com/postgres"><img alt="PlanetScale PostgreSQL" src="https://img.shields.io/badge/PlanetScale_PostgreSQL-6C47FF?style=flat-square&amp;logo=planetscale&amp;logoColor=white"></a>
  <a href="https://www.tinybird.co/"><img alt="Tinybird" src="https://img.shields.io/badge/Tinybird-007D68?style=flat-square"></a>
  <a href="https://vercel.com/"><img alt="Vercel" src="https://img.shields.io/badge/Vercel-354CC9?style=flat-square&amp;logo=vercel&amp;logoColor=white"></a>
  <a href="https://railway.com/"><img alt="Railway" src="https://img.shields.io/badge/Railway-7F36BA?style=flat-square&amp;logo=railway&amp;logoColor=white"></a>
  <a href="https://ai-sdk.dev/"><img alt="AI SDK" src="https://img.shields.io/badge/AI_SDK-A93173?style=flat-square"></a>
  <a href="https://json-render.dev/"><img alt="json-render" src="https://img.shields.io/badge/json--render-0879AB?style=flat-square"></a>
  <a href="https://solana.foundation/"><img alt="Solana" src="https://img.shields.io/badge/Solana-007552?style=flat-square&amp;logo=solana&amp;logoColor=white"></a>
</p>

The **terminal** runs SvelteKit, Svelte 5, TypeScript, and Bun on Vercel. Better Auth handles sign-in, Drizzle manages app data in **PlanetScale PostgreSQL**, and Lightweight Charts renders price histories. Cardinal AI uses the Vercel AI SDK and OpenRouter, with json-render assembling interactive views from validated market data.

**Data Engine** runs Rust workers and an Axum API on Railway. It matches records from traditional and onchain marketplaces, including Solana venues, against the reviewed catalog. Toasty manages catalog and editorial data in PlanetScale PostgreSQL. Tinybird serves completed sales and daily prices as separate datasets, and Hugging Face stores source evidence.

## Open Source Projects

| Project | What we're building | Links |
| --- | --- | --- |
| **Sixpack** | A local-first Rust database with human-readable storage and a typed, SQL-free API. | [GitHub](https://github.com/onelabresearch/sixpack) · [File format](https://github.com/onelabresearch/sixpack/blob/main/packages/docs/file-format.md) |
| **Astryx Notebooks** | A local-first notebook prototype that combines executable TypeScript with Markdown, HTML, CSS, and JSON cells. | [GitHub](https://github.com/onelabresearch/astryx) · [Notebook format](https://github.com/onelabresearch/astryx/blob/main/FORMAT.md) |
| **Rustvex** | A design for a Rust-native document database on PostgreSQL, with typed queries and realtime subscriptions. | [GitHub](https://github.com/onelabresearch/rustvex) · [Architecture](https://github.com/onelabresearch/rustvex/blob/main/ARCHITECTURE.md) |
| **Mog** | An AI agent toolkit for marketing research, content, and campaign workflows. | [GitHub](https://github.com/onelabresearch/mog) · [Website](https://mog2.vercel.app/) |
| **Chui** | A retro instant messenger for the terminal. | [GitHub](https://github.com/onelabresearch/chui) |
