# Observant Websites: A Pattern for the Two-Reader Web

Sometime around June 2026, [bots passed humans](https://www.nbcnews.com/tech/tech-news/bot-web-traffic-overtaken-human-web-traffic-data-shows-rcna348522) as the majority of traffic to web pages — 57.5% of HTTP requests to HTML content, per Cloudflare, about eighteen months ahead of their own CEO's forecast. The driver is not scraping, it's **delegation**: agents browsing on a person's behalf. A human shopping for a camera visits five sites; their agent visits five thousand.

Here is the uncomfortable part: this second reader cannot see most of the web we built. Vercel and MERJ analyzed [500M+ AI crawler fetches](https://vercel.com/blog/the-rise-of-the-ai-crawler) and found that GPTBot, ClaudeBot and PerplexityBot execute **zero JavaScript**. They fetch the raw HTML response and stop. If your site is a client-rendered app — a beautiful `<div id="root"></div>` that hydrates into an experience — the systems that increasingly mediate discovery and purchase see a blank page. Google renders JS (a decade of Web Rendering Service investment), which is exactly the trap: you rank #1 on Google, Search Console looks healthy, and you are invisible to ChatGPT, Claude and Perplexity simultaneously.

The panic response is to strip sites down into fast, tidy, soulless documents — hand people the machine's version of ourselves. I think that's the real loss, and it's also unnecessary. The web already learned to adapt to the screen (*responsive*) and to ability (*accessible*). The next property in that lineage adapts to the **observer** — who is reading, human or machine. I've been calling sites that do this **observant**.

> **observant** *(adj., of a website)* — aware that it is being observed, and able to resolve itself into the right state for whoever is looking: a rendered, expressive experience for a human; clean, structured content for a machine. One page, one source of truth, two states.

The physics framing is exact, not decorative. In the double-slit experiment, the system holds two states in superposition until the act of observation collapses it into one. An observant page works the same way: it holds a rich human experience and a clean machine document in superposition, from a single source. A browser that executes JavaScript collapses it into the experience; an agent that doesn't collapses the same URL into structure. The observer decides what's real. (This is also why it isn't cloaking — more below.)

## Three-layer architecture

**Layer 1 — the semantic floor** (shared): the actual content — real words, headings, structured data — exists in the initial HTML response, before any JavaScript runs. Server-side rendering or static generation. Both readers start here. Non-negotiable, because agents don't run your scripts.

**Layer 2 — the negotiated representation** (for the machine): when a client asks for a machine format, the server returns clean Markdown of the *same content* at the *same URL*. This is HTTP content negotiation — in the spec since 1999. Cloudflare's benchmark: a blog post drops from [16,180 HTML tokens to 3,150 Markdown tokens](https://blog.cloudflare.com/markdown-for-agents/), an 80% reduction; heavy e-commerce pages hit 95%. Token efficiency is not a nicety — ten HTML pages blow past many context windows on markup alone; the same ten pages as Markdown leave room for forty more sources. Cheaper to read means more likely to be retrieved, cited, and transacted with.

**Layer 3 — the experience layer** (for the person): the motion, the 3D, the scroll choreography, the brand — added by exactly the JavaScript agents decline to run. No user-agent sniffing: the enhancement fires for a browser that executes it and simply never happens for a client that doesn't. This is progressive enhancement; the agent era just made the cost of ignoring it legible.

The property that keeps the whole thing honest: layers 2 and 3 are **projections of the same layer-1 source**. Nothing to keep in sync. Nothing to hide.

## Operations

Like any pattern, it reduces to a few operations you can run today.

### 1. Diagnose (15 minutes)

The gap is invisible in analytics but trivial to test:

```bash
# What an AI agent actually receives from your page (it will never run the JS):
curl -sA "GPTBot" https://yoursite.com | head -c 3000

# Is your actual content in that response? Zero is a fire alarm:
curl -sA "GPTBot" https://yoursite.com/your-key-page | grep -ci "something you sell"

# Are you accidentally blocking the readers you want? (More enterprise sites are than is comfortable.)
curl -s https://yoursite.com/robots.txt | grep -iE "gptbot|claudebot|claude-user|perplexitybot|oai-searchbot"

# Does your site negotiate? (Most don't — yet.)
curl -sI -H "Accept: text/markdown" https://yoursite.com | grep -iE "content-type|vary"

# Rough token cost for an agent to read you (~4 chars/token):
echo $(( $(curl -sA "GPTBot" https://yoursite.com | wc -c) / 4 ))
```

Two non-terminal versions: disable JavaScript in DevTools and reload — what remains is roughly what an agent sees. Or ask an assistant directly: *"Read https://yoursite.com and summarize the first two paragraphs."* Watch whether it can.

Or use the live tools that accompany this essay: [**Two Readers**](https://gonzalocsv.github.io/observant-websites/two-readers.html) shows any URL side by side — what a person sees vs. the raw response a machine pulls — and the [**AI-Readiness Audit**](https://gonzalocsv.github.io/observant-websites/audit.html) scores a page on the five checks that actually determine whether an agent can read you.

### 2. Fix the floor (the highest-leverage move)

Core content and structured data must be in the initial HTML.

- **Already server-rendered** (WordPress, Rails, Django, Hugo, plain HTML): you have the floor. Skip to negotiation.
- **Next.js / Nuxt / SvelteKit / Remix**: you have SSR available — verify you're actually using it. A `"use client"` tree that fetches content on mount is a blank page to agents. Server components / `load` functions / loaders put content in the response.
- **Astro / Eleventy / plain SSG**: zero-JS-by-default is the observant floor for free. This is why docs sites keep winning AI citations.
- **Legacy SPA you can't migrate**: pre-render as a fallback (build-time snapshots, or edge prerendering for known crawler UAs). Last resort — and the prerendered content must be identical to the rendered app, or you've built a cloaking liability.

Verify with view-source, not with a plugin's settings page. If the words aren't in `Ctrl+U`, they don't exist for the second reader.

### 3. Add negotiation (three rungs, cheapest first)

**Rung 1 — static markdown siblings.** Build a `.md` twin for every page and advertise it. Works on any static host, no server logic:

```html
<link rel="alternate" type="text/markdown" href="/pricing.md" title="Markdown version">
```

Stripe exposes "View as Markdown / Copy for LLM" on docs pages; Mintlify serves any docs page as markdown by appending `.md`. Same idea.

**Rung 2 — true content negotiation.** Same URL, `Accept` header decides. Express:

```js
app.get("/*", (req, res, next) => {
  res.set("Vary", "Accept"); // ALWAYS — or caches will serve markdown to browsers
  if (req.accepts(["text/html", "text/markdown"]) === "text/markdown") {
    return res.type("text/markdown").send(renderPageAsMarkdown(req.path));
  }
  next();
});
```

Next.js middleware:

```ts
// middleware.ts
import { NextRequest, NextResponse } from "next/server";

export function middleware(req: NextRequest) {
  const wantsMd = (req.headers.get("accept") ?? "").includes("text/markdown");
  const res = wantsMd
    ? NextResponse.rewrite(new URL(`/md${req.nextUrl.pathname}`, req.url)) // route that returns .md
    : NextResponse.next();
  res.headers.set("Vary", "Accept");
  return res;
}
```

**Rung 3 — edge conversion.** Cloudflare ships [Markdown for Agents](https://blog.cloudflare.com/markdown-for-agents/) as a zone-level toggle: HTML→Markdown conversion at the edge when a client sends `Accept: text/markdown`, no origin changes, with an `x-markdown-tokens` header so you can see what you saved.

The demand side already exists: coding agents like Claude Code and OpenCode send these `Accept` headers today. Sentry, Stripe, Vercel and Mintlify already serve markdown to agents by one rung or another.

### 4. Make the meaning explicit

JSON-LD (Schema.org: `Organization`, `Product`, `Article`, `FAQPage`) lets an agent extract who you are, what you sell, and what it costs without inferring it from prose — **server-rendered**, in the initial HTML:

```html
<script type="application/ld+json">
{"@context":"https://schema.org","@type":"Product",
 "name":"Field Jacket","offers":{"@type":"Offer","price":"180.00","priceCurrency":"EUR",
 "availability":"https://schema.org/InStock"}}
</script>
```

The caveat that catches most teams: schema injected by client-side JavaScript (tag managers, most SEO plugins) is invisible to AI crawlers, exactly like any other client-rendered content. View-source or it didn't happen.

### 5. Measure the second reader

- Instrument your CDN for agent traffic by user-agent and by format requested.
- Track AI referrers separately (`chatgpt.com`, `perplexity.ai`, `gemini.google.com`, `copilot.microsoft.com`) — they're small but convert wildly better: [14.2% vs 2.8%](https://www.averi.ai/blog/javascript-rendering-gap-ai-crawlers) for standard Google clicks in one independent study.
- Test citation directly: ask the assistants questions your content should answer, monthly, and log whether you're the answer.
- Manage to AI-native metrics — citation rate, schema coverage, AI-referred conversion — not just rankings.

## What this is not

**It is not cloaking.** The distinction is mechanical, not rhetorical:

| | Cloaking | Observant |
|---|---|---|
| Branches on | **who** is asking (user-agent sniffing) | **which format** is requested (`Accept` header) |
| Serves | different substance to bots vs. humans | same substance, different encoding |
| Standing | prohibited; manual penalties, de-indexing | standard HTTP since 1999 |
| Practiced by | the thing search engines punish | Cloudflare, Stripe, Sentry, Vercel |

One page in superposition, honestly collapsed. Every observer receives a faithful projection of the same source. There is no second, hidden reality.

**It is not llms.txt.** An honest pattern has to say what doesn't work. On the current evidence, llms.txt is not consulted by any major answer engine during retrieval: Dries Buytaert [pulled a month of logs](https://dri.es/markdown-llms-txt-and-ai-crawlers) across Acquia's fleet and found ~5,000 llms.txt requests out of 400M — 0.001%, nearly all from SEO audit tools. Google's John Mueller compared it to the keywords meta tag. The flaw is structural: a file you curate about yourself is a weak signal to an evaluator. It *is* genuinely used by coding agents and IDE tooling, so ship one if that's your audience — a half-day forward-compatibility bet, not a visibility lever. The real levers are the floor and the negotiation.

**It is not a bot-traffic strategy.** Most bot traffic today is training crawlers that return [almost nothing](https://www.digitalapplied.com/blog/ai-crawler-bot-traffic-statistics-2026-data-reference): block or tariff those as you see fit. Observant is about the *agentic* slice — the one acting for a human with intent, the one beginning to transact. Every major platform shipped commerce protocols this past year (ACP, UCP, AP2, MCP); the first-generation checkouts were admittedly overhyped, but the direction is set, and the sites being read cleanly now are the ones agents will transact with when the standards settle.

## Why "observant" and not another acronym

The space is already growing acronyms — GEO, AEO, "agent experience." They all describe optimizing *for* the machine, which quietly concedes that the human version is a liability. The point of the word observant is that it names a property of the **site**, not a marketing channel: like *responsive* and *accessible* before it, it's a standard a page either meets or doesn't, testable in one line of curl. Responsive gave us "does it work on mobile?" Accessible gave us "can everyone use it?" This one gives us:

**"Is your site observant?"**

The fear that machine-readable means machine-looking is false — beauty and legibility are different axes, served by different layers, projected from one source. Keep the soul for the person. Give the structure to the machine. Lose nothing.

## Prior art, credited

Naming a thing is not inventing it, and this pattern stands on a lineage worth citing. One URL, many representations, is as old as the web itself: Tim Berners-Lee's [Generic Resources](https://www.w3.org/DesignIssues/Generic.html) (1996), content negotiation in HTTP since 1999 (now [RFC 9110](https://httpwg.org/specs/rfc9110.html)), Luke Wroblewski's [RESS](https://www.lukew.com/ff/entry.asp?1392=) (2011). Even the superposition metaphor was applied to responsive design back in 2017 ([Björn Wilmsmann](https://bjoernkw.com/2017/02/26/design-quantum-superposition/), with the device as the observer) — the agent era just made the collapse binary and gave it economic teeth.

The agent-era synthesis has been assembling in public for two years: Sahar Mor's ["agent-responsive design"](https://www.aitidbits.ai/p/agent-responsive-design) (Nov 2024), Netlify's "agent experience," Cloudflare's [Markdown for Agents](https://blog.cloudflare.com/markdown-for-agents/) and [Agent Readiness score](https://blog.cloudflare.com/agent-readiness/), Vercel's Agent Readability spec, and — closest of all — Bart Waardenburg's ["The Responsive Design Moment for AI Agents"](https://isagentready.com/en/blog/the-responsive-design-moment-for-ai-agents) (Mar 2026), which pairs the `@media`→`Accept` analogy with "same URL, same data, different presentation." The cloaking-vs-negotiation question was litigated in public in early 2026 (John Mueller contra, [MERJ](https://merj.com/blog/the-agent-readable-web-serving-the-right-representation-to-the-right-crawler) and others pro); this essay takes a documented side in that debate, it doesn't open it.

What this essay contributes is the name and the frame: a property of the **site**, in lineage with responsive and accessible, defined observer-symmetrically rather than agent-centrically — one word a team can ask of any page, testable in one line of curl.

---

*A reference implementation of this essay — served observant itself, with a markdown twin, server-rendered JSON-LD, and the live demos — is at [gonzalocsv.github.io/observant-websites](https://gonzalocsv.github.io/observant-websites/) ([source](https://github.com/gonzalocsv/observant-websites)).*

*If you make your site observant — or build tooling for any of the rungs above — leave a link in the comments. Curious especially about negotiation middleware for frameworks beyond the ones covered, and about anyone measuring citation rate systematically.*
