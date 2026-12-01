# Hi, I'm Fairuz Anadi 👋

**Backend & systems developer · CSE undergraduate at AUST, Dhaka**

Most of what I build starts with something I can see from where I live — traffic
that doesn't move, bins that overflow, a fridge full of things quietly going bad.
Then a hackathon gives me 24 hours and I find out whether the idea survives
contact with a deadline.

🌐 [**fairuz-anadi.vercel.app**](https://fairuz-anadi.vercel.app) &nbsp;·&nbsp;
💼 [LinkedIn](https://linkedin.com/in/fairuz-anadi) &nbsp;·&nbsp;
✉️ fairuzanadi@gmail.com

---

## 🚀 Featured Projects

### 🚢 [The Promised Port](https://github.com/fairuz-anadi/hampton_gamejamplus) · [Play on itch.io ↗](https://hampton-08.itch.io/the-promised-port) · [Pitch video ↗](https://youtu.be/gduOiyw1Uqs)
> The Captain's voice is warm, the orders are simple, and something about this voyage is off.

A co-op ship game for 1–3 players, made by a team of four for Game Jam+ 2026/27.
You're the newest crew member on a passenger liner. Every timed order from the
Captain can be obeyed, faked or refused, and each choice quietly moves three hidden
meters (Captain's Trust, Ship Safety, Crew Trust) that decide which of four endings
you reach. Bots fill empty crew seats, and one of them is secretly working for the
Captain.

`Unity 6` `C#`
🌍 **Continental Semifinalist**, Game Jam+ 2026/27 (in progress)

---

### ⚡ [GridWise](https://github.com/fairuz-anadi/gridWise) · [Live ↗](https://gridwise-hampton.onrender.com)
> "Keep 40% battery overnight, no charging at peak." Most energy tools can't take that as input.

GridWise can. An operator types constraints in plain English and a linear program
turns them into an optimal 24-hour schedule for a campus microgrid of batteries,
solar and grid imports. Our preliminary-round entry at BUP CSE Fest 2026, and the
project that took us to the final.

`Python` `FastAPI` `SciPy / HiGHS` `Pydantic` `React 19` `TypeScript` `Docker`
🏁 **Finalist**, BUP CSE Fest 2026 Software & AI Hackathon (top 50 of 450 teams)

---

### ⛽ [FuelGuard](https://github.com/fairuz-anadi/bup_hampton)
> Built on site in the BUP CSE Fest 2026 final.

A decision-support backend for fuel operations, run against the organisers' fuel
supply simulator. Every call to the simulator has timeouts, retries and a circuit
breaker; allocation writes are idempotent; a human approves, modifies or rejects
each recommendation before anything is sent; Postgres buffers through outages; and
Prometheus + Grafana dashboards show what the system is doing.

`Python` `FastAPI` `PostgreSQL` `Docker` `Prometheus` `Grafana`

---

### 🗑️ [SafaiTrack](https://github.com/fairuz-anadi/SafaiTrack)
> Waste trucks here run the same route whether the bins are full or empty.

SafaiTrack predicts which bins will overflow — OLS regression on fill history —
then plans around them with Dijkstra, priority-weighted nearest neighbour, and
2-opt. In simulation the routes come out **~31% shorter** than the fixed schedule
they replace. You can report an overflowing bin over SMS, because not everyone
has a smartphone, and the whole interface runs in Bangla as well as English.

`React 19` `TypeScript` `Hono` `Drizzle ORM` `libSQL` `Leaflet`
🎓 Built for **IEEE SEU SB REACT 2026** — Project Showcasing (Senior)

---

### 🚦 [Goli Transit](https://github.com/fairuz-anadi/Goli_Transit) · [Live ↗](https://goli-transit.vercel.app)
> Dhaka has alleys too narrow for a car. A rickshaw gets through. On foot you get further still.

So the shortest route depends on what you're willing to ride. Goli Transit plans
across car, rickshaw, and walking modes over a 58-node, 212-edge graph of the city,
including alleys only rickshaws and pedestrians can use. It charges a penalty every
time you switch modes and reroutes itself when it hears about congestion. Placed 4th
at the AUST CSE Carnival hackathon, then went on to win Champion at the IEEE WIE Day
2026 National Idea Presentation Competition.

`Laravel` `PHP` `JavaScript` `Docker` `TomTom API`
🏆 **Champion**, IEEE WIE Day 2026 · 🎖️ 4th place, AUST CSE Carnival Hackathon · Top 10, Techathon Nationals 2026
---

### 🔬 [quantization](https://github.com/fairuz-anadi/quantization)
> Shrinking a language model makes it cheaper to run. Does it cost Bengali more than it costs English?

I couldn't find a clean answer, so I ran the experiment. Qwen2.5-3B across FP16,
INT8, and NF4, evaluated on BELEBELE in English, Bengali, Sinhala, Assamese, and
Nepali. The design was frozen before any results came in, the statistics are real
(Wilson intervals, exact McNemar, paired bootstrap on the interaction term), and
246 tests guard the pipeline — mostly so I can't quietly fool myself.

`Python` `PyTorch` `transformers` `bitsandbytes` `LaTeX`
📊 15-cell evaluation grid · manuscript in progress

---

### 🎓 [CampusOS](https://github.com/fairuz-anadi/cse-carnival-hampton) · [Live ↗](https://campusos.vercel.app)
> Most "AI assistants" are a chat box sitting in front of an FAQ. This one actually books the room.

CampusOS pairs a campus data dashboard with an agent that takes real actions
against live records — booking rooms, registering for events, checking what's
free on Thursday. It calls tools across five data systems, asks for clarification
when the request is ambiguous, and refuses when it should.

`Next.js` `JavaScript` `SQLite` `OpenAI / Groq / Gemini`
🏁 Built for the **AI Build Hackathon**, AUST CSE Carnival 8.0

---

### 📝 [Markable](https://github.com/fairuz-anadi/hampton) · [Live ↗](https://markable-hampton.vercel.app)
> Two students write nearly the same answer. One gets 7, the other gets 4.

Markable marks against a faculty-approved rubric, then goes looking for the places
where the marking drifted — scripts marked more harshly as the evening wore on,
near-identical answers that landed marks apart. It shows its working, quoting the
exact span of text a judgement rests on.

`Next.js` `TypeScript` `React` `OpenAI API`

---

### 🧊 [FridgeMama](https://github.com/fairuz-anadi/leftover-chef) · [Preview ↗](https://fridgemama.vercel.app)
> Point your phone at the fridge. It tells you what's in there and what's about to turn.

Detection, shelf-life estimates from food-science tables, and a three-tier warning
before things spoil — then recipes ranked by whatever is closest to the edge.
Runs entirely offline: no cloud, no account, no internet. I built the Laravel
backend behind it.

`Laravel 10` `React 19` `FastAPI` `YOLO-World` `PostgreSQL`
🔍 ~49 item classes recognised with no labeled dataset

---

## 🧩 Also Built

| Project | The one-line version | Stack |
|---|---|---|
| [Final Kick](https://github.com/fairuz-anadi/Final-Kick) · [Play ↗](https://hampton-08.itch.io/final-kick) | Kick, rewind, kick harder, until the dead factory breathes. Rewind scrubs to any moment, not just the last one. 🥉 2nd runners-up, IUT 12th ICT Fest Game Jam (about 50 teams) | `Godot 4.7` `GDScript` |
| [FridgeToFork](https://github.com/fairuz-anadi/FridgeToFork) · [Live ↗](https://fridgetofork-theta.vercel.app) | Not "what do I want to cook" but "what can I cook with what's already here." 44 unit tests. | `Laravel 10` `React 19` `PostgreSQL` |
| [Shesh Prohor](https://github.com/fairuz-anadi/SHESH-PROHOR) · [Play ↗](https://shesh-prohor.vercel.app) | Protect a family through one tense night, deciding on hints from a TV and radio you're not sure you trust. 🥉 3rd place, Game Jam | `JavaScript` |
| [Chef's Atlas](https://chefs-atlas.vercel.app) | Recipes as a map. JWT auth, ratings, reputation leaderboards, admin moderation. | `Laravel` `React` `MySQL` |
| [QuickDoc](https://github.com/fairuz-anadi/QuickDoc) | Doctor appointment booking, end to end. | `MERN` |
| [SwitchBoard](https://github.com/fairuz-anadi/SwitchBoard) | Office IoT monitoring: 15 simulated devices behind one Laravel API, with a React dashboard and a Discord bot. | `Laravel` `React` `Node.js` |

---

## 🛠️ What I Reach For

**Backend**
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat&logo=laravel&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Hono](https://img.shields.io/badge/Hono-E36002?style=flat&logo=hono&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)

**Frontend**
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

**Data & ML**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)

**Everything else**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Godot](https://img.shields.io/badge/Godot-478CBF?style=flat&logo=godotengine&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)

---

## 🏅 Things I've Won

- 🏆 **Champion** — IEEE WIE Day 2026 National Idea Presentation Competition, Southeast University *(Goli Transit)*
- 🌍 **Continental Semifinalist** — Game Jam+ 2026–27 *(The Promised Port, in progress)*
- 🏁 **Finalist** — BUP CSE Fest 2026 Software & AI Hackathon, top 50 of 450 teams *(GridWise, then FuelGuard on site)*
- 🥉 **2nd Runners-Up** — IUT 12th ICT Fest Game Jam, about 50 teams *(Final Kick)*
- 🔟 **Top 10** — Techathon Nationals & Rover Summit 2026, Project Showcasing *(Goli Transit)*
- 🎖️ **4th Place** — AUST CSE Carnival 7.0 Hackathon *(Goli Transit)*
- 🥉 **3rd Place** — AUST CSE Carnival 7.0 Game Jam *(Shesh Prohor)*
- 🏏 **Champion & Player of the Tournament** — AUST CSE Cricket Championship, as team captain
- 🎤 **Champion** — Confab Seminar, on climate change
- 🥋 **Bronze Medalist** — Korean Cup, Taekwondo Federation

Away from the keyboard I captained the AUST CSE side to the departmental cricket
title, sing on stage at university events, play guitar, and sign up for more game
jams than is strictly sensible.

---

## 📫 Get in touch

I'm looking for a **backend software engineering internship**: APIs, databases,
and the algorithms behind them. Mostly I want to work somewhere my code gets
reviewed by people better than me.

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://fairuz-anadi.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/fairuz-anadi)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:fairuzanadi@gmail.com)
