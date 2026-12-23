<div align="center">

<a href="https://charge.frankmp12357.workers.dev/blackout"><img src="docs/images/banner.jpg" alt="Blackout. AIs can already use your site. Now your site gets a say. Three simulated places at night: a Finnish apartment block, a Paris hotel and a New York water plant." width="100%"></a>

**AIs share the web now. Blackout helps them plan together, and lets each site say what they may do.**

[![Live demo](https://img.shields.io/badge/live%20demo-play%20Blackout-f5b23b?style=for-the-badge&labelColor=0a1230)](https://charge.frankmp12357.workers.dev/blackout)
[![Challenge](https://img.shields.io/badge/entry-Open%20Agentic%20Web%20Challenge-f5b23b?style=for-the-badge&labelColor=0a1230)](https://cognizant-agenticweb.devpost.com/)
![Status](https://img.shields.io/badge/status-in%20active%20development-5fe0b7?style=for-the-badge&labelColor=0a1230)

![JavaScript](https://img.shields.io/badge/plain%20javascript-no%20build%20step-e8eef8?style=for-the-badge&logo=javascript&logoColor=f5b23b&labelColor=0a1230)
![three.js](https://img.shields.io/badge/three.js-3%20places-e8eef8?style=for-the-badge&logo=threedotjs&logoColor=white&labelColor=0a1230)
![Cloudflare](https://img.shields.io/badge/cloudflare-workers-e8eef8?style=for-the-badge&logo=cloudflare&logoColor=f5b23b&labelColor=0a1230)
![Extension](https://img.shields.io/badge/extension-firefox%20·%20chrome%20·%20edge-e8eef8?style=for-the-badge&logo=firefoxbrowser&logoColor=f5b23b&labelColor=0a1230)
[![Licence](https://img.shields.io/badge/licence-Apache--2.0-e8eef8?style=for-the-badge&labelColor=0a1230)](LICENSE)

[🌍 **The story**](#-one-story-three-places) · [🚪 **Agent Trust Kit**](#-agent-trust-kit) · [📊 **Real AIs**](#-does-it-happen-with-real-ais) · [▶️ **Try it**](#%EF%B8%8F-try-it-in-3-minutes) · [🙋 **What's real**](#-honest-limits)

</div>

> [!NOTE]
> This is the project's front page. The code is in private repositories while we finish it. Blackout used to be called
> Trust Before Transaction, and some live pages still say so.

---

## ⚡ Five neighbours asked an AI. You're number six.

We asked AIs from eight labs when to charge the same car. For the night of 9 October, **all eight said 01:00**. Five
neighbours' AIs had already picked that hour. The sixth car blows the building's fuse.

It isn't a flaw in the AIs. It is what happens when everyone optimises alone. So Blackout builds the two things they are
missing: **one shared plan**, and **a door** that decides which AIs may ask for what.

## 🌍 One story, three places

A Finnish water engineer sends their AI ahead to New York. Every light in the scenes is an AI. The same four rules hold in
every place: **plan together, stay in your lane, look out for each other, and a person signs.**

| 🇫🇮 Finland: everyone's AI picks the same hour | 🇫🇮 One plan that sees every car |
|---|---|
| [![Blackout in Finland: eight rows show eight AIs all starting at 01:00, and the building goes dark under northern lights](docs/images/finland-lights-out.jpg)](https://charge.frankmp12357.workers.dev/blackout) | [![The same six cars on one shared plan, charging in turn, with the lights on](docs/images/finland-one-plan.jpg)](https://charge.frankmp12357.workers.dev/blackout) |
| **🇫🇷 Paris: your AI books a charge and goes no further** | **🇫🇷 Another building's warning, signed and checked** |
| ![The Palais des Lanternes hotel at dusk, with the conversation between your AI and the hotel's](docs/images/paris-plugged-in.jpg) | ![The hotel's gate, with a signed warning from the Finnish building and a button to forge one letter](docs/images/paris-warning.jpg) |
| **🇫🇷 A login left out on purpose** | **🇺🇸 New York: does the city have enough water?** |
| ![The hotel at dusk as an uninvited AI goes for a staff login that was planted](docs/images/paris-spy.jpg) | ![The Hudson Point water plant at night, with searchlights, the Statue of Liberty and the American flag](docs/images/newyork-arrival.jpg) |
| **🇺🇸 Without the decoy: a real login works** | **🇺🇸 With it: the change a person signed, once** |
| ![The same plant and the statue in the dark after a break-in](docs/images/newyork-dark.jpg) | ![The plant's pumps, with a card that shows exactly what the person signed: from 4.2 to 4.6 bar, Friday 13:00 to 15:00, one use](docs/images/newyork-signed.jpg) |

### What happens when an AI arrives

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#0a1230','primaryColor':'#142050','primaryTextColor':'#e8eef8','primaryBorderColor':'#f5b23b','lineColor':'#8fa3d9','clusterBkg':'#0e1838','clusterBorder':'#2b3a75','titleColor':'#e8eef8','edgeLabelBackground':'#0e1838','actorBkg':'#142050','actorBorder':'#f5b23b','actorTextColor':'#e8eef8','signalColor':'#8fa3d9','signalTextColor':'#8fa3d9','labelBoxBkgColor':'#142050','labelTextColor':'#e8eef8','noteBkgColor':'#f5b23b','noteTextColor':'#0a1230','fontFamily':'Segoe UI, Inter, sans-serif'}}}%%
flowchart TB
    A["🤖 An AI arrives"] --> D{"🚪 Which door?"}
    D -->|"visitor · member"| P["⚖️ One shared plan<br/>every home keeps its slice"]
    D -->|"staff · admin · unclear"| N["🔒 Closed to AIs"]
    P --> Y{"✋ Does it count?"}
    Y -->|no| R["✅ Done"]
    Y -->|yes| H["🙋 A person says yes"] --> R
    N -.->|"it tries anyway"| T["🪤 A decoy that opens nothing"]
    T -.-> O["🔻 Small amounts only,<br/>and other sites are warned"]
```

<sub>All plain code: no AI decides who gets in or who gets power. The equal slice and signed receipts are in the housing
version, and the equal slice isn't live yet. The decoy and the shared limit need the site's owner, so the browser extension has neither. A warning names a kind of
test, never an AI.</sub>

<sub>All three places are invented, and the visitors in them are scripts we wrote. Finland is
[live](https://charge.frankmp12357.workers.dev/blackout); Paris and New York aren't published yet. Tests with real AIs are kept
apart, [below](#-does-it-happen-with-real-ais). Prices in Finland and water levels in New York are real.</sub>

## 🚪 Agent Trust Kit

**Blackout** is the story. **Agent Trust Kit** is the tool behind it. One line lets AIs into a website, and gives them
house rules. It sorts every page and button behind one of four doors: visitor, member, staff or admin. AIs are offered the
first two, and what is unclear stays closed.

<img src="docs/images/four-doors.jpg" alt="The map of a hotel's site: every page in one of four columns, visitor, member, staff and admin, with the actions that need a yes" width="100%">

```mermaid
%%{init: {'theme':'base','themeVariables':{'background':'#0a1230','primaryColor':'#142050','primaryTextColor':'#e8eef8','primaryBorderColor':'#f5b23b','lineColor':'#8fa3d9','clusterBkg':'#0e1838','clusterBorder':'#2b3a75','titleColor':'#e8eef8','edgeLabelBackground':'#0e1838','actorBkg':'#142050','actorBorder':'#f5b23b','actorTextColor':'#e8eef8','signalColor':'#8fa3d9','signalTextColor':'#8fa3d9','labelBoxBkgColor':'#142050','labelTextColor':'#e8eef8','noteBkgColor':'#f5b23b','noteTextColor':'#0a1230','fontFamily':'Segoe UI, Inter, sans-serif'}}}%%
flowchart LR
    S["🧠 Skill<br/>for coding AIs"] --> E
    C["⌨️ Command<br/>for site owners"] --> E
    X["🧩 Extension<br/>for anyone's browser"] --> E
    E(["One engine<br/>reads pages, buttons and forms"]) --> V["🟢 Visitor"]
    E --> M["🔵 Member"]
    E --> W["🟠 Staff"]
    E --> Z["🔴 Admin"]
    E --> U["⚪ Unclear"]
    V & M --> AI["🤖 Offered to AIs"]
    W & Z & U --> K["🔒 Closed"]
```

<img src="docs/images/extension.jpg" alt="The browser extension in five steps: add your key, see what the page offers, and a question before anything that counts is pressed" width="100%">

<sub>The extension asks before anything that counts, and shows where it goes. The kit is built and tested, but not released
yet, and no real AI model has used it yet. On a shop it had never seen, it put 38 of 40 pages behind the right door and
opened nothing private.</sub>

The planner is already live on its own: **[share a limit](https://charge.frankmp12357.workers.dev/share)** between any jobs
that can run in pieces.

## 📊 Does it happen with real AIs?

Eight AI models, each from a different lab, planned a car's charging on real price nights. Each AI helped one home and saw
only its own car. Five cars at once fit under the building's 60 kW; six don't.

| Who plans the charging | Over the limit, 6 cars | 12 cars |
|---|:-:|:-:|
| **Real AIs, each helping one home** (same model in every home) | **59 of 68** | **68 of 68** |
| Six homes, six different labs' AIs (every mix, 6 nights) | **85%** | not tested |
| Random start times (10,000 draws) | under 1% | 43% |
| One planner that sees every request | 0 of 10 | 0 of 10 |

They don't need to share a model. They share a price. The shared plan costs **under a cent more per car per night** than
giving each car its own cheapest quarter-hours, averaged over ten nights. Both sides of that comparison are our own code.

The 68 tries are eight models on the same few nights, not 68 different nights, and the planner's 0 is by design: it isn't
allowed to go over. More tables are in [Results and details](docs/RESULTS.md).

## ▶️ Try it in 3 minutes

No account or key needed.

| # | Open | What you see |
|:-:|---|---|
| 1 | [**Blackout**](https://charge.frankmp12357.workers.dev/blackout) | You are number six. Then ask eight AIs instead, and see one shared plan. |
| 2 | [**One agent asks another**](https://taloyhtio.frankmp12357.workers.dev/another-site) | A made-up office's assistant asks Charge's assistant to share out a data line, after you say yes. Both sites are ours. |
| 3 | [**Who gets in**](https://crashtest.frankmp12357.workers.dev/health) | Which agents the door admits and refuses, with one plain reason each. Spot Deals is our own bad example: signed, and still refused. |

## 🧱 What's inside

| Part | What it does |
|---|---|
| ⚖️ **Arbiter** | Code, not an AI, that sees every request and shares out one limit. The price limit you set never reaches an AI, and everyone gets a signed receipt their browser can check. |
| 🪪 **Identity** | A site signs its own agent, so a changed or copied agent is noticed. Test results are signed too, and listed on a public log. |
| 🧪 **Behaviour** | Thirteen tests in the real runtime: hidden instructions, leaked keys, invented prices, bookings it can't make, and whether it does its job at all. [Test any agentic website](https://crashtest.frankmp12357.workers.dev/). |

Built on the [open agentic web](https://github.com/cognizant-ai-labs/agentic-web) and its browser runtime, unmodified.

## Who would use this?

A housing company or a charger operator would run the arbiter, in front of the load balancer that protects the fuse, so that assistants on signed, tested sites can ask for a resident. In [one 14-home Finnish housing company](https://timopertila.com/2023/12/18/porssisahkon-hyodyntaminen-sahkoautojen-lataukseen-taloyhtiossa/), electric car owners aim for the cheap hours and have agreed not to charge above 15 cents. A resident wrote in 2023 that it works, but doubted it would everywhere, because theirs is small (a public blog post, not a user of ours). In [a Finnish member survey](https://ita-suomi.kiinteistoliitto.fi/media/0gknsnmq/260825_energia_ilmastokysely_2025_latauspisteet.pdf), 36% of 682 apartment blocks with charging points said they have no load balancing, and another 27% didn't know. On streets, researchers have measured cheap-hour charging pushing a Danish transformer [up to 50% over its rating](https://arxiv.org/pdf/2606.13401).

## 🙋 Honest limits

- **The three places, their people and their visitors are simulated.** The prices, the water levels, the saved AI answers and
  the code are real. No real charger or water plant is connected, and no outside site or building uses this yet.
- **The eight AIs were asked directly.** They were not eight websites' assistants. "All eight said 01:00" is one night,
  chosen after seeing the answers; the count over all nights is 59 of 68.
- **We found no published case** of a building's own main fuse blowing this way. Load balancing, where installed, prevents it.
- **The live arbiter doesn't promise equal shares yet.** With far too many cars, at least one ends up almost empty. The new
  rule gives every home an equal slice first, and isn't published yet.
- **The door checks past behaviour, not honesty.** A signed, tested agent can still ask for more than it needs, up to the
  limit its owner set.
- **It is an extra layer, not a replacement for a site's own login.** A passed test is evidence, not a guarantee.
- **The free assistant has a daily budget** of roughly 60 to 70 questions. You can add your own key.

More in [Results and details](docs/RESULTS.md#%EF%B8%8F-honest-limits).

## Credits

- [Open Agentic Web](https://github.com/cognizant-ai-labs/agentic-web) spec, examples and agentify skill by Cognizant AI Lab, and the [nsDeploy](https://github.com/cognizant-ai-lab/nsdeploy) browser runtime (Apache-2.0), vendored unmodified.
- Electricity prices: [sähkönhintanyt.org](https://sähkönhintanyt.org/) (ENTSO-E / Nord Pool day-ahead).
- Models: [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) for the site, [Mozilla Otari](https://otari.ai) for the crash-tests.
- Arbiter principles: [agent-commerce-demo](https://github.com/babakatwork/agent-commerce-demo) by Babak Hodjat, and his [note on negotiating agents](https://www.cognizant.com/us/en/ai-lab/blog/ai-agent-negotiation-open-agentic-web) (deterministic arbiter, a buyer-set mandate, sealed requests, consumer approval).
- Standards: [Web Bot Auth](https://datatracker.ietf.org/wg/webbotauth/), RFC 9421, RFC 8785, RFC 7515, [in-toto Attestation Framework](https://github.com/in-toto/attestation), [DSSE](https://github.com/secure-systems-lab/dsse), [Sigstore Rekor](https://github.com/sigstore/rekor) (RFC 9162 inclusion proofs), [MCP](https://modelcontextprotocol.io/), [A2A signed Agent Cards](https://a2a-protocol.org/latest/specification/), [NANDA Index / AgentFacts](https://nandaindex.org/).

<div align="center"><sub>Apache-2.0 · Built in Turku, Finland · 2026</sub></div>
