<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/beacon-bay.jpg">
  <img src="./assets/beacon-bay.gif" alt="A lighthouse across a twilight bay beneath amber clouds" width="100%">
</picture>

<h1>
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/hello.png">
    <img src="./assets/hello.gif" alt="Hey, I'm Amogh!" width="720" height="96">
  </picture>
</h1>

I study computer science at **UT Austin**. I like getting models small enough to run on my own machine, then throwing weird inputs at them to see where they break.

<a href="https://amoghastagi.dev/"><img src="./assets/portfolio.svg" alt="Portfolio" width="111" height="30"></a>
<a href="https://www.linkedin.com/in/amoghastagi/"><img src="./assets/linkedin.svg" alt="LinkedIn" width="111" height="30"></a>

## Things I’ve built

- **[Blindspot](https://blindspot.amoghastagi.dev/)** · I built a local toolkit that groups classifier mistakes, checks them on separate data, and ranks what to label next. In the synthetic demo, **92.25% overall accuracy** hides **62 errors in 137 backlit frames**. [Watch the 58-second demo ↗](https://blindspot.amoghastagi.dev/#demo) · [Source and benchmarks](https://github.com/amohash/blindspot)
- **[Reef Guard](https://github.com/srisain-ux/IronGuard)** · At HackUTD, our team paired MiniLM embeddings with an attention-based PyTorch GRU to predict scam family, next stage, and turns until the first sensitive request. The model runs in the browser through ONNX Runtime Web. Across 259 held-out synthetic threads, it warned **2.35 turns early** on average and flagged **0.77%** of benign threads. [Try a sample conversation ↗](https://amoghastagi.dev/#reef)
- **[Nook](https://github.com/amohash/nook)** · One deterministic TypeScript scorer ranks venues across seven weighted components and applies strict hours, price, and amenity filters. The Express API and offline React Native fallback share that scorer. Cached filter changes make **zero SerpApi calls**, and all three layers produced identical rankings across **168 automated checks**. [Try the ranker ↗](https://amoghastagi.dev/#nook)
- **[Cutback](https://github.com/amohash/cutback)** · Resamples audio to 16 kHz and runs Whisper in a Web Worker using **28-second windows with 4-second overlap**. The editor recalculates and exports SRT timestamps after timeline cuts. Footage stays on your device. [Open the editor ↗](https://cutback-pi.vercel.app/)
- **[Counterpart](https://github.com/amohash/counterpart)** · Exposes **11 WebMCP tools** for reading a 24-month financial model, running scenarios, and reviewing proposed edits. BroadcastChannel syncs proposals across tabs, and only the user can approve a change to the forecast. [Try a proposal ↗](https://counterpart-eight.vercel.app/)

## In the field

### JUMP Transit · Software Engineering Intern

- Cut React Native load times by **30%** across 120 timed trials on four iOS and Android devices by removing unnecessary re-renders and deferring nonessential UI.
- Shipped **5+ React Native and Cloudflare features** and fixed **10+ mobile bugs** involving location detection, map rendering, accessibility, payment feedback, and crash stability.
- Used PostHog location surveys to guide driver staging alongside hexagonal pickup indexing and driver-availability filters. Average pickup time fell by **about five minutes** in a two-week before-and-after evaluation.

### Kinetik Tech LLC · Business Lead Intern

- Built Python extraction pipelines with Playwright, Selenium, and BeautifulSoup. Paginated GitHub contributor and stargazer queries with GraphQL and sourced **10,000+ contacts** across several platforms.
- Validated and deduplicated records in Supabase and added structured error logging by source. The automated outreach workflow drove **100+ registrations** for a $35,000 AI agent competition.

## Lately

I’m experimenting with market replay in **Fadeout** and crash-safe Go workers in **Rewind**. Away from the keyboard, I’m trying to sew a pair of selvedge jeans from scratch. [Current work & interests ↗](https://amoghastagi.dev/#now)
