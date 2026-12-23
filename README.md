[![Ebrahim Alkhamesi • Local-first systems and applied AI • Sana’a, Yemen](./local-first.png)](https://ebrahim.pro)

I’m a software engineer and the founder of **[Mosaed](https://mosaed.app)**. I build sync engines that keep apps usable offline and AI assistants that work with live application data.

[Portfolio](https://ebrahim.pro)　·　[LinkedIn](https://www.linkedin.com/in/ebrahim-alkamesi-368470187/)　·　[Email](mailto:contact@ebrahim.pro)

## Local-first systems

I built a shared TypeScript sync engine for **iOS, Android and the web**. The core handles synchronization. Platform adapters connect it to SQLite in React Native and the browser.

| Engineering problem | How I handled it in [Mosaed](https://ebrahim.pro/projects/mosaed) |
| :--- | :--- |
| **The app closes during a write** | I commit the local change and its outbox entry in one SQLite transaction. They succeed or fail together. |
| **The server commits but the response is lost** | The client retries with the same operation identity. For receipted operations, the server can return the stored result without applying the change twice. |
| **A device misses updates** | Each client pulls changes from a PostgreSQL change log using a cursor. If that cursor is too old, the client can rebuild its local view from a resumable snapshot. |

## Applied AI

**Read-only agents**　·　`LangGraph` `TypeScript` `Bun` `SSE`

I built Mosaed’s assistant to answer questions about business data. I enforce read-only access in the tool executor. The model can query records, but it has no write tools to call. The mobile client receives answers over a server-sent event stream.

**[Conversational search](https://ebrahim.pro/projects/ai-assistant-ehjezlee)**　·　`Python` `FastAPI` `OpenAI` `LangGraph` `WebSockets`

I connected Ehjezlee’s assistant to live property listings. When a guest asks for a beachfront chalet and then says “something cheaper,” the assistant updates the budget while keeping the location filter. The search runs against the listing database.

## Backend & product engineering

- **[Ehjezlee](https://ebrahim.pro/projects/ehjezlee-platform)** — I led the booking platform from MongoDB schema design to deployment. I built the NestJS API and React admin panel, with live availability across three apps.
- **[Malaeb](https://ebrahim.pro/projects/malaeb-yemen)** — I built a React scheduling dashboard for sports venues to review bookings and resolve calendar conflicts.
- **[Talabya](https://ebrahim.pro/projects/talabya-platform)** — I built the merchant portal and admin panel for an e-commerce platform.
