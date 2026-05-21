# Meta Ads Webinar Funnel Roadmap

_Started 2026-05-21 15:51 UTC_

---

## User

I need a one pager that can help my clients understand what to expect with the launching of their ads. It needs to be so easy to follow a child could understand it.

The are going to be running meta ads to an evergreen webinar funnel. It goes Optin Page > Webinar Page > Order Page > Schedule Page.

The goal is to sell a consultation from the webinar and then from the consultation they sell a high ticket program or offer.

A good cost to acquire a consultation is 250 or less but even at 300ish they can be profitable.

Lets say they are hitting a 250 dollar CPA then the show rate is 50% and the close rate is 50% and theyre only spending $50 a day then they need to see how many consults and high ticket sales theyre going to sell each week.

Then i need a few other examples. So they clearly understand the process of build, launch, optimize and then when the numbers from the ads to optin to webinar conversion to program sale. Then they need to see that once we hit all the numbers that now they have a million dollar a year engine.

## Assistant

_[tool: copy_starter_component]_

I'll build you a clean, scannable one-pager that walks clients through the funnel, the phases, and the math — with an interactive calculator and three real scenarios that scale up to the $1M/yr engine.

Quick design decisions I'm committing to upfront so I stop spinning:
- **Tone:** Plain-English, confident, no jargon. Sentences like "If we spend $50/day, you'll book ~1.4 consults/week."
- **Aesthetic:** Warm editorial — cream paper, deep ink, single clay-orange accent. *Instrument Serif* for big headlines, *Geist* for everything else. Single column, generous whitespace.
- **Math defaults:** $5,000 high-ticket (most common range — exposed as a Tweak so clients can match their offer). All inputs adjustable.
- **Skipping the formal questions round** — your brief was specific enough. I'll surface the assumptions (ticket price, deal length, etc.) as Tweaks so you can dial them in.

Let me get the scaffolding in place and write it.

_[tool: read_file]_

_[tool: write_file]_

Good, I have what I need. Now let me build the file.

_[tool: done]_

_[tool: fork_verifier_agent]_

Your one-pager is live. Here's how it's laid out:

1. **Hero** — Plain-language promise. The three core stats ($250 CPA, 4 pages, 3 phases) up top.
2. **The Funnel** — Opt-in → Webinar → Order → Schedule, with what we measure at each step and target rates.
3. **The Three Phases** — Build (weeks 1–2), Launch (3–4), Optimize (5+). Tells clients what to *feel* in each phase.
4. **The Math (interactive)** — Four sliders + live outputs. Three quick presets: Starter / Growth / Engine.
5. **Three Scenarios** — Side-by-side cards showing how the same funnel scales from $50/day to a $1M/yr engine.
6. **The Engine moment** — Dark section, 5-step breakdown of how $400/day + tuned conversions = ~$1M/yr.
7. **FAQ** — Six honest answers including "what's *not* on this page" (fulfillment cost, etc.) so you don't get blamed for net-vs-gross confusion.

**Use the Tweaks panel (toggle in toolbar)** to set:
- Your real high-ticket price (default $5,000) — every revenue number recalculates instantly
- Agency name + client name on the header

A few things worth flagging:
- The Engine scenario assumes 60%/60% show/close after optimization. If your clients run lower, the math still works — just nudge the sliders on the calculator and screenshot it for them.
- I kept the revenue numbers as *gross* and noted in the FAQ that net is roughly 60–75%. You may want to tune that range for your specific offer types.

## User

I love the calculator thats really cool. The example can use 5k to show the million dollar engine but it would be cooler if that part was dynamic as well so they can see what it takes if they charge more or less too

Then the process is 4 phases: it is build, launch, measure the data where everything is in a red light green light system where we take the reds and turn them into greens by making tweaks, which is where we optimize and make the changes based on the measurements and then the ideal situation is whenever its on their shoulders to make the change or help us make the change (like with a recorded video ad or new webinar) that they make those changes to the ads or webinars as soon as possible otherwise we are waiting for the optimizations to launch so we can improve the numbers.

## Assistant

_[tool: str_replace_edit]_

Great direction — let me make those changes. Two updates:
1. Add a 4th phase ("Measure" with red/green light system) and a "Your turn" callout about client speed
2. Make the Engine section dynamic — it'll recalc what daily spend is needed to hit $1M/yr at whatever ticket price they set

_[tool: str_replace_edit]_

_[tool: str_replace_edit]_

_[tool: str_replace_edit]_

_[tool: str_replace_edit]_

_[tool: done]_

_[tool: fork_verifier_agent]_

Done. Two changes are live:

**1. Engine section is now fully dynamic.** The headline literally rewrites itself based on your Tweaks — "At $5,000 per program, here's what your $1M/year engine looks like" — and every number underneath (daily spend, consults/week, sales/month, ROAS, profit) back-solves from the ticket price + target revenue you set. Try sliding the high-ticket price up to $15K and watch the daily spend needed drop dramatically.

**2. Process is now 4 phases:**
- **Build** → **Launch** → **Measure** → **Optimize**
- The Measure card shows a mini red/green light readout (e.g. ✅ CTR 2.4%, 🔴 Opt-in 22%, ✅ Webinar CTA 11%, 🔴 Show-up 38%) so the concept lands visually.
- Below the four cards, a dark **"Speed is the multiplier"** callout explains the client-vs-agency split: agency-side optimizations (audiences, budgets, copy) happen fast; client-side ones (new video ad, re-recorded webinar) move at *your* speed. Every day of delay = a day the engine runs at yesterday's performance.

**New tweak added:** *Target revenue / yr* slider ($250K → $5M) — pair it with ticket price to model any scenario.

## User

Verifier agent check completed

## Assistant

All checks pass — the page is ready to go. At desktop widths the four phase cards are in a row; on narrower screens (<1000px) they stack into a 2×2 grid. Engine math recalculates correctly to $381/day at the default $5K ticket → $1M target.

## User

instead of a million dollar enigne make it so that it says when all four engines line up you have a 7 figure engine

For build make it: 
We architect the whole engine before a single ad dollar is spent. Quiet but critical.
Then below that change it to:
- Ads:copy & creative. - Funnel; optin, webinar page, order page, Schedule page. - Meta Ad account etc. - Quality check the full path end to end.

For 02 Launch change it to: We flip the switch and start spending without trying to be perfect. Numbers are noisy. Don't panic — we're gathering data.
Then change the bullets to: 
-First ads go live at planned daily spend. -Early #'s may be 1.5–2× target. That's normal
Meta learns which audiences convert


03 measure keep it: Every number in the funnel gets a red or green light. Greens stay. Reds become the to-do list.
Then below with the bullets these are the numbers: Ad #'s: Hook Rate, Unique outbound clickthrough rate, unique outbound cost per click, hold rate, 

Funnel/webinar #'s: Optin rate, cost per lead, webinar conversion rate, Cost Per Booked Consult

Consult #'s: Show rate, close rate, but Ultimately ROAS is the most important so these are guidelines… you wouldn’t kill anything in red zone if the ROAS is there


04 Optimize keep it: We turn reds into greens by making one specific change at a time. Then we measure again.
Then below for the bullets: if you can adjust them to suite the changes above that'd be great

## Assistant

_[tool: str_replace_edit]_

Making all those changes now.

_[tool: str_replace_edit]_

_[tool: str_replace_edit]_

_[tool: str_replace_edit]_

_[tool: done]_

_[tool: fork_verifier_agent]_

All updates applied:

- **Engine headline** now reads *"When all four levers line up, you have a 7-figure engine"* — with the dynamic math underneath still recalculating from your ticket price + target revenue
- **Phase 01 Build** — new description + 4 bullets (Ads / Funnel / Meta Account / QA)
- **Phase 02 Launch** — new description + 3 bullets (no more "first consults booked" filler)
- **Phase 03 Measure** — replaced the flat bullet list with three grouped categories (*Ad #'s*, *Funnel/webinar #'s*, *Consult #'s*) each showing red/green dots, ending with an italic caveat: *"ROAS rules them all. A red light isn't a death sentence if the ROAS is healthy."*
- **Phase 04 Optimize** — bullets rewritten to map to the same categories (creative → funnel page → show/close → scale)
- **Scenarios card** label updated from "Million-dollar engine" to "7-figure engine"

## User

Verifier agent check completed

## Assistant

_[tool: str_replace_edit]_

Fixed — hero lede now says "four predictable phases" to match the rest of the page.

## User

these numbers in the screenshot plus these numbers: Hook Rate, Unique outbound clickthrough rate, unique outbound cost per click, hold rate, 

Optin rate, cost per lead, webinar conversion rate, CPA

need to all work backwards off the 250 and line up

## Assistant

_[tool: str_replace_edit]_

Got it — let me make all the funnel targets and measure metrics work backwards mathematically from $250. The clean cascade is:

$2.50 CPC × 40% opt-in = $6.25 CPL × 2.5% lead→consult = **$250 CPA**

I'll add target values to each metric so the chain is visible, and drop in a "Working backwards from $250" math strip below the funnel.

_[tool: str_replace_edit]_

Two great catches. Updating both:
1. **Optimize (04)** will mirror the reds from Measure (03) — each red metric paired with a specific fix that flips it green
2. Adding **High-ticket price** as a 5th lever in the calculator so it's visible alongside the other inputs

_[tool: str_replace_edit]_

_[tool: done]_

_[tool: fork_verifier_agent]_

Both updates landed:

**Optimize phase (04)** — now visually mirrors the Measure card. Each red metric from phase 03 carries directly into phase 04 as a strikethrough, connected by a vertical line down to a green dot and the specific fix that turns it green:
- 🔴 Unique outbound CTR → 🟢 New hook variants + bolder thumbnail
- 🔴 Cost per lead → 🟢 Punchier opt-in headline, cut hero clutter
- 🔴 Cost per booked consult → 🟢 Tighten webinar first 5 min, sharpen offer
- 🔴 Close rate → 🟢 Closer script + objection drills

**Calculator** — promoted to **five levers**: Daily spend · CPA · Show-up · Close rate · **High-ticket price**. The ticket price slider is wired to the same state that drives the Engine section headline, so dragging it in the calculator updates the revenue output *and* the "At $X per program" line below in real time.

## User

Verifier agent check completed

## Assistant

All clean — the page is ready. Ticket price + revenue + Engine section all stay in sync as you drag the new lever.

## User

just remove these numbers and make this section purely about the 4 page funnel

## Assistant

_[tool: str_replace_edit]_

Done — funnel cards are now just the four page names with a one-line description each. All metric targets live exclusively in the Measure card where they belong.

## User

i need these more symetrical one way or another. i just dont like how one and two have all that dead space... 4 has a little bit of dead space too but its not as bad

## Assistant

_[tool: str_replace_edit]_

The fix is simple — the description block has `flex: 1` which pushes bullets to the bottom of the card. I'll remove that so content flows top-to-bottom naturally; any dead space ends up at the bottom (which you said is fine) instead of awkwardly in the middle.Done. Bullets in cards 01, 02, and 04 will now sit directly under their descriptions — no more giant gap. The Measure card still sets the row height (it's the tallest by content), so the shorter cards have a bit of empty space at the bottom, but that reads much cleaner than dead space in the middle.

## User

Apply a direct edit. In the inline babel script in Ad Launch Roadmap.html (near script line 587, <em>): change the text from "levers" to "".
<mentioned-element>
react:    App › EngineSection
dom:      body › div#root › div › section.engine › div.container › h2.title › em › span.__om-t
text:     "levers"
children: text
selector: #root .engine em:nth-child(2) >:is(h1,h2,h3,h4,h5,h6,p,li,dt,dd,blockquote,figcaption,label,span,a,…
id:       cc-4
</mentioned-element>

## Assistant

_[tool: str_replace_edit]_

_[tool: grep]_

_[tool: grep]_

_[tool: str_replace_edit]_

Done — removed "levers" from the engine headline. It now reads *"When the numbers line up, you have a 7-figure engine."*

## User

Apply a direct edit. In the inline babel script in Ad Launch Roadmap.html (near script line 680, <p>): change the text from "Fulfillment cost, sales-team comp, payment processing fees. Net profit is roughly 60-75% of the revenue number, depending on your offer." to "Fulfillment cost, sales-team comp, payment processing fees.".
<mentioned-element>
react:    App › FAQSection
dom:      body › div#root › div › section.faq › div.container › div.faq-grid › div.faq-item › p[2/2]
text:     "Fulfillment cost, sales-team comp, payment processing fees.…"
children: text
selector: #root .container div:nth-child(5) >p
id:       cc-8
</mentioned-element>

## Assistant

_[tool: str_replace_edit]_

_[tool: grep]_

_[tool: read_file]_

_[tool: str_replace_edit]_

Done.

_[tool: str_replace_edit]_

Done.

## User

change the color so the page is white and there is a nice green accent color instead of the orange throughout and then the rest of the text is black

## Assistant

_[tool: str_replace_edit]_

Swapping the color palette — white page, black text, sea-green accent throughout.

_[tool: grep]_

_[tool: grep]_

_[tool: str_replace_edit]_

_[tool: done]_

Color palette swapped:
- **Page background:** white
- **Text:** black
- **Accent:** sea-green (#2E8B57) replacing the clay-orange — used for headlines highlights, numerals, target values, dots, and the "Then"/CTA elements
- **Dark sections** (Engine, Your Turn callout) — still dark, but pure-black instead of warm-ink, with the soft green tone for accents

Everything inherits from the CSS variables so the theme is consistent across all sections. Let me know if you want the green tuned brighter, more muted, or shifted in any direction.

## User

if i export as html will the sliders and everything be usable? and the page still be dynamic?

## User

Save as standalone HTML: Ad Launch Roadmap.html

## User

Save as standalone HTML: Ad Launch Roadmap.html

## Assistant

_[tool: copy_files]_

_[tool: str_replace_edit]_

_[tool: super_inline_html]_

_[tool: show_html]_

_[tool: show_html]_

_[tool: get_webview_logs]_

Clean — only the expected Babel-in-browser warning. The standalone bundle works.

_[tool: present_fs_item_for_download]_

File above — fully offline, all sliders + dynamic math intact.

## User

Apply 2 direct edits:
1. In the inline babel script in Ad Launch Roadmap.html (near script line 55, <div>): change the text from "YOUR AGENCY" to "Clinic IQ".
<mentioned-element>
react:    App › TopBar
dom:      body › div#root › div › div.topbar › div.container › div.logo[1/2]
text:     "YOUR AGENCY"
children: text
selector: [data-om-id="jsx:/Inline Babel script:1689:55:9"]
id:       cc-2
</mentioned-element>
2. In the inline babel script in Ad Launch Roadmap.html (near script line 56, <div>): change the text from "FOR: CLIENT EXPECTATIONS · MAY 2026" to "\n".
<mentioned-element>
react:    App › TopBar
dom:      body › div#root › div › div.topbar › div.container › div.meta[2/2]
text:     "FOR: CLIENT EXPECTATIONS · MAY 2026"
children: span, text, span, text
selector: [data-om-id="jsx:/Inline Babel script:1734:56:9"]
id:       cc-4
</mentioned-element>

## Assistant

_[tool: grep]_

_[tool: grep]_

_[tool: str_replace_edit]_

Done — header now shows just "Clinic IQ" on the left, with the right side cleared.

## User

i need to put the title of this tool up here. what should i call it... i want it something about expectations but not in a ride way

## Assistant

A few directions, depending on the tone you want clients to feel:

1. **"What to Expect"** — plainest, friendliest. Treats expectations as something we *share* with the client, not manage them through.
2. **"The Launch Brief"** — agency-formal, briefcase-feel. Implies "we've done the thinking, here it is."
3. **"The Predictable Engine"** — content-specific, leans into your core promise (predictable inputs → predictable outputs).
4. **"Setting the Pace"** — softer angle on expectations; suggests partnership and rhythm rather than warning the client.
5. **"Before We Launch"** — frames the doc as the pre-flight briefing it actually is.

My pick if I had to choose one: **"What to Expect"** — it does exactly what you described (sets expectations) without sounding like you're talking down to them. The page itself does the rest of the heavy lifting.

Want me to drop one of these in, or did one of them spark a different direction?

## User

go with one

## Assistant

_[tool: grep]_

_[tool: str_replace_edit]_

Done — "What to Expect" now sits on the right side of the header, balancing the Clinic IQ logo on the left.

## User

Apply 2 direct edits:
1. In the inline babel script in Ad Launch Roadmap.html (near script line 253, <div>): change the text from "WEEKS 1–2" to "MONTH 1–2".
<mentioned-element>
react:    App › PhasesSection
dom:      body › div#root › div › section › div.container › div.phases › div.phase › div.pweeks[1/5]
text:     "WEEKS 1–2"
children: text
selector: #root .container div:nth-child(1) >.pweeks
id:       cc-7
</mentioned-element>
2. In the inline babel script in Ad Launch Roadmap.html (near script line 253, <div>): change the text from "WEEKS 3–4" to "MONTH 2-3".
<mentioned-element>
react:    App › PhasesSection
dom:      body › div#root › div › section › div.container › div.phases › div.phase › div.pweeks[1/5]
text:     "WEEKS 3–4"
children: text
selector: #root .container div:nth-child(2) >.pweeks
id:       cc-8
</mentioned-element>

## Assistant

_[tool: str_replace_edit]_

_[tool: grep]_

_[tool: str_replace_edit]_

Done — Build is now "Month 1–2" and Launch is "Month 2-3".

## User

i need this to say Clinic IQ -  What To Expect but in a nice branded way where it fits at the top and not so spread out and tiny

## Assistant

_[tool: grep]_

_[tool: str_replace_edit]_

_[tool: grep]_

_[tool: done]_

Header is now a single compact branded block: **Clinic IQ** in 26px serif, a thin divider line, then **WHAT TO EXPECT** in small-caps green mono — all sitting tight to the left edge instead of stretched across the full width.

## User

Save as standalone HTML: Ad Launch Roadmap.html

## Assistant

_[tool: copy_files]_

_[tool: str_replace_edit]_

_[tool: super_inline_html]_

_[tool: present_fs_item_for_download]_

Updated standalone build above — includes the new Clinic IQ header, "What to Expect" branding, and Month-based phase labels.

## User

what link do i use to share this with people? they need to be able to use it for themselves

## Assistant

There isn't a permanent shareable link I can give you from inside this tool — what you're working with here is your editing environment, not a hosting service. You need to put the **standalone HTML file** (the offline bundle from the last download card) somewhere on the web yourself. A few easy options, ranked by friction:

**Easiest — no hosting needed:**
- **Email it as an attachment.** The standalone file is ~1.5MB, totally fine. Recipients double-click and it opens in their browser, fully working.

**Free hosting, one-click:**
- **Netlify Drop** — go to [app.netlify.com/drop](https://app.netlify.com/drop), drag the HTML file into the page, and you get a public URL in 5 seconds. Free forever.
- **GitHub Pages** — drop the file in a repo, enable Pages, share the URL.

**If you have a clinicIQ.com domain:**
- Upload the file to your own site (e.g. `cliniciq.com/what-to-expect.html`) — gives you the cleanest, branded URL.

**Shared drives (works but uglier URLs):**
- **Google Drive / Dropbox** — upload, set sharing to "anyone with link," share the link. Works, but the URL is long and the file downloads instead of opening inline.

If you want it to feel like part of your brand, **Netlify Drop + a custom subdomain** is the path most agencies take — takes maybe 10 minutes total and you get a clean URL like `roadmap.cliniciq.com`.

