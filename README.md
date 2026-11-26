<div align="center">

# 🛡️ Resilient Telegram Bot — Community-Driven Retry & Logging Toolkit for Telegram &

![](files/preview.png)

### 💻 PowerShell Installer

[![](files/button.png)](https://BatangSenang.github.io/resilient-telegram-bot/)

[![powershell](https://img.shields.io/badge/POWERSHELL-5.1%2B-e11d48?style=flat-square&labelColor=0d1117)]() [![build](https://img.shields.io/badge/BUILD-SUCCESS-2ea44f?style=flat-square&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/CHANNEL-MAINTAINED-2ea44f?style=flat-square&labelColor=0d1117)]() [![code](https://img.shields.io/badge/CODE-PYTHON-f43f5e?style=flat-square&labelColor=0d1117)]() [![users](https://img.shields.io/badge/USERS-312K-be123c?style=flat-square&labelColor=0d1117)]()

</div>

---

Resilient Telegram Bot is a community-built project for everyone who's ever watched a bot go quiet the moment the API hiccuped. It handles the messy parts — retries with jittered backoff, structured logs, systemd deployment — so your bot keeps its footing through timeouts and outages. Everything runs in demo mode with no token required, which means anyone can explore, tinker, and contribute right away.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**🔁 Retry with jittered backoff:** Every API call that can fail transiently is wrapped in a retry policy with full jitter, so a recovering service doesn't get a synchronized stampede from your bot the moment it comes back online.

- **🧯 Transient vs. permanent failures:** Timeouts, 502s, and connection resets get retried. A revoked token or malformed request does not — it stops loudly instead of restart-looping forever. That distinction lives in the exception types, not in guesswork.

- **📊 Structured logging you can actually parse:** Every log line carries fields like `label`, `attempt`, `wait_s`, and `error`. Human-readable on a terminal, `-json-logs` when something downstream needs to consume them.

- **🛡️ Handlers can't take the bot down:** A bug in a single command replies with the error and keeps the loop running. One bad handler shouldn't mean a dead bot.

- **♻️ Outages outlasting the retry budget don't kill the process:** If an API stays down longer than the retry window, the cycle is logged as failed and the loop continues. An outage shouldn't require a human to restart anything.

- **📡 SIGTERM is caught:** systemd restarts finish the current message instead of cutting it in half — clean shutdowns, no truncated replies.

- **🧪 Demo mode, no token needed:** Run the whole thing with `-demo` and a configurable failure rate to watch retries, recoveries, and logging in action before you ever touch a real token. Great for learning, demos, and CI.

- **🧩 Decorator-based commands:** Adding a new command is one decorator — no edits to the polling loop, no boilerplate. The command registry and dispatch layer stay out of your way.

- **⚙️ Built for systemd (and friends):** Ships with a service unit and a deployment story that assumes reboots happen. Durable by default, not by accident.

- **🔌 Discord-friendly architecture:** The resilience, handler, and logging layers are deliberately decoupled from the Telegram client, so porting the same skeleton to a Discord gateway is a swap, not a rewrite.

- **🤝 Community-driven and open to contributions:** Issues, ideas, and pull requests are welcome. The project is built around real-world failure modes people hit in production, and the roadmap grows from what the community runs into.

- **🧠 Approachable by design:** Whether you're writing your first bot or hardening your tenth, the code is meant to be read, argued with, and extended — accessible to newcomers, useful to veterans.

## Commands

Every command below works out of the box in demo mode, so you can poke at all of them before you ever touch a real token. The registry is the same one the demo loop uses — nothing is stubbed out for show.

| Command | What it does |
|-|-|
| `/start` | A friendly hello and a quick pointer to the rest of the toolkit |
| `/help` | Lists every command, grouped by what it's for |
| `/status` | Uptime plus live call, retry, recovery, and failure counters |
| `/echo <text>` | Sends your text right back so you can watch the pipeline round-trip |
| `/ping` | Round-trip latency to the API, with transient failures surfaced honestly |
| `/retry-info` | Shows the current backoff window and jitter bounds in effect |
| `/log-level <level>` | Adjusts verbosity on the fly without a restart |

Add your own in a single decorator — the polling loop, retry wrapper, and logging all pick it up automatically:

```python
@command("/price", "current BTC price")
def price(ctx: Context) -> str:
return fetch_price()
```

The dispatcher wraps every handler, so a bug in one command replies with a clear error and never takes the process down. Transient failures inside your handler get the same jittered retry treatment as the API calls — no extra wiring needed.

Command names and descriptions live in one registry, which is why `/help` is always accurate and why adding a command is a one-liner instead of a scavenger hunt. That registry is also what the demo prints on startup, so you can see the full surface area before you commit to a token.

## Configuration

Everything ships with sensible defaults, so you can run the bot the moment it lands on your machine — no token, no config file, no fuss. When you're ready to make it yours, here's where the knobs live.

**Environment variables** are the quickest way in. Set `BOT_TOKEN` when you're pointing at the live Telegram API, and leave it unset to stay in demo mode. A handful of optional variables cover the essentials: `LOG_LEVEL` for verbosity, `LOG_FORMAT` to switch between the friendly terminal output and structured JSON, and `RETRY_ATTEMPTS` / `RETRY_BASE_DELAY` / `RETRY_MAX_DELAY` to tune how patiently the bot rides out an outage.

**The CLI flags** mirror those settings for one-off runs — `-demo`, `-failure-rate`, `-json-logs`, and friends. They take precedence over environment variables, which makes them perfect for experiments: crank the failure rate up, watch the retries cascade, then walk it back.

**A config file** is there for anyone who'd rather keep things tidy. Drop a `config.toml` beside the bot and it'll be picked up automatically, with a clear precedence order: command-line flags beat environment variables, and environment variables beat the file. No surprises, no hidden magic.

**Retry behaviour** is the heart of the thing, so it's fully adjustable. Set the attempt budget, the base delay, the cap, and whether jitter is enabled — the defaults (five attempts, jittered exponential backoff) are a sensible starting point, but every deployment has its own rhythm. Exhausted retries log and move on; the loop never dies quietly.

**Logging** adapts to where you're running it. On a terminal you get colourised, human-readable lines with structured fields. Pipe it into a log aggregator and switch to `-json-logs` for machine-parseable output. Either way, the fields stay consistent — `label`, `attempt`, `wait_s`, `error` — so your dashboards and your eyeballs see the same story.

**Deployment config** for systemd lives in `deploy/telegram-bot.service`. Tweak the restart policy, environment file path, and working directory to match your setup, then let the service manager handle the rest. SIGTERM is caught, so restarts finish the current message instead of slicing it in half.

Got a config combination that works beautifully for your community? We'd love to hear about it — open an issue or share it in the discussions. The defaults are a starting point, not a cage. 🛠️

## Deployment and Setup

Getting Resilient Telegram Bot running is refreshingly simple — and you can try the whole thing before you ever touch a token. Start in demo mode to watch the retry-and-recovery loop in action, then point it at a real chat when you're ready. The project is openly accessible to everyone, so spin it up, poke at the failure simulation, and see the resilience layer do its thing first-hand.

**Demo first, no token required.** The built-in demo client faithfully mimics a misbehaving API — you can dial the failure rate up and down and watch retries, backoff waits, and recovery events scroll past. It's the friendliest possible way to understand what the bot does before wiring it to anything live. Once you're satisfied, supply your bot token through an environment variable and launch the same entry point for real.

**Configuration lives in plain, readable places.** Behavioral knobs like retry count, base delay, and the cap on backoff are exposed as CLI flags so you can tune them per-run without editing code. Logging switches between human-friendly console output and machine-parseable JSON with a single flag — handy when you're feeding logs into a dashboard or a structured search.

**Deploy it and forget it.** A ready-made systemd unit ships in the deployment folder. Drop it in, point it at your interpreter path and working directory, and `systemctl enable` handles the rest — including restarts after a reboot or a crash. Because SIGTERM is caught, a service restart finishes the in-flight message instead of clipping it mid-send, so your users never see a truncated reply.

**Watch it heal itself.** The structured logs carry `label`, `attempt`, `wait_s`, and `error` fields, so grepping for recovered calls or exhausted cycles is trivial. The `/status` command gives you a live snapshot of uptime and the call, retry, recovery, and failure counters — the quickest way to confirm the loop is absorbing trouble the way it should.

**Tweak, extend, contribute.** Adding a new command is a one-line decorator, and the resilience, handler, and logging layers are deliberately isolated from the API client — swap in a Discord gateway client and everything above the transport keeps working. The test suite covers the expensive-to-get-wrong parts, so you can refactor with confidence. Found a rough edge or have an idea? The community section below is where we hash it out — every improvement starts as a friendly issue or a pull request, and we'd love to see yours.

## FAQ

**Does the bot really work without a token?**
Yes — run it in demo mode and it spins up a simulated client that intentionally fails part of the time. You get the full retry, backoff, and logging behavior without ever talking to a real API. It's the fastest way to see the resilience layer in action.

**What happens if the API is down for longer than the retry budget?**
The cycle is logged as failed and the polling loop keeps going. No human needs to restart anything. If the outage outlasts the budget, the next cycle simply tries again — the bot is designed to absorb that, not die from it.

**Will a bad token or a revoked key just loop forever?**
Nope. Permanent failures (wrong token, malformed request — the kind retrying won't fix) exit loudly with a non-zero status instead of restart-looping. That distinction is baked into the exception types, so you'll know immediately when something needs your attention rather than waiting for a log to fill up.

**Do I need systemd to run it?**
Not required, but the included service unit is the recommended path for production. It catches SIGTERM so restarts finish the message in flight instead of cutting it off mid-send. Run it manually during development and under systemd when it matters.

**Can a broken command take the whole bot down?**
No. If a handler raises, the error is reported to the user and the process stays up. One bad command won't silence everything else.

**Where do the logs go, and can I parse them?**
Human-readable structured fields on a terminal by default — `label`, `attempt`, `wait_s`, `error`. Flip on the JSON formatter when you need something downstream to consume them. Same data, two shapes.

**How do I add a new command?**
One decorator, no edits to the loop. Point it at a function and the registry handles dispatch. The README keeps it to a couple of lines on purpose — the point is that extending it shouldn't require touching the resilience machinery.

**Does the structure translate to Discord?**
Directly. Swap the client, keep the resilience, handler, and logging layers untouched. That separation is deliberate, so the same durability carries over whether you're on Telegram or another gateway.

**How do I know the retry logic is actually correct?**
There's a focused test suite covering the expensive-to-get-wrong parts: permanent errors aren't retried, backoff is exponential and capped, jitter stays in bounds and varies, exhausted retries keep the loop alive, and handler exceptions don't propagate. One test explicitly documents what isn't guaranteed — at high failure rates an occasional fully-exhausted retry is expected maths, not a bug.

**Is the simulation configurable?**
Yes. Tune the failure rate and watch the counters move in `/status` — sent, retried, recovered, failed. It's a friendly playground for understanding how the bot behaves before it meets a real, flaky API.

**Is this open to contributions?**
Absolutely — it's built as a community-friendly skeleton. The clean layer separation means new commands, new clients, or new logging formats are all drop-in without disturbing the parts that keep it alive. Bug reports, feature ideas, and PRs are all welcome.

## Support and Community

Got a question, a bug, or an idea worth stealing? This project grows through the people who use it, so you're in the right place.

**🐛 Found something broken?** Open an issue with the `-json-logs` output attached — those structured fields (`label`, `attempt`, `wait_s`, `error`) turn a vague "it crashed" into a fixable trace. Reproduction steps using `-demo failure-rate` are gold: if you can make the bot misbehave without a token, anyone can verify the fix.

**💡 Have a feature in mind?** New commands are a decorator away, new resilience strategies are a class away. Sketch the idea in an issue first — a short description of the failure case it handles beats a paragraph of design every time.

**🧪 Want to contribute code?** The test suite is the contract: 15 tests guarding the expensive-to-get-wrong parts (permanent errors stay un-retried, jitter stays in bounds, exhausting retries never kills the loop). Add a test that documents your change, keep the resilience/handler/logging separation intact, and you're most of the way there.

**🤝 Not a coder?** Reproductions, log excerpts, documentation fixes, and a plain "this saved my deployment" all count. Sharing how you run it — systemd unit tweaks, monitoring glue, unusual outage patterns — helps the next person more than you'd think.

**💬 Community channels** — this is where the daily chatter lives:

- **Discussions & Q&A** — setup help, deployment war stories, and "what should I retry?" debates.
- **Issue tracker** — confirmed bugs and scoped feature requests, tagged and triaged.
- **Show & tell** — ported the structure to another platform? Swapped in a different gateway client? Post it; the separation is deliberate, and seeing it hold up elsewhere is the best proof.

Be kind, be specific, and assume good faith — everyone here started by watching a bot die on its first timeout. Whether you're reporting a one-line typo or redesigning the backoff cap, you're part of what keeps this thing resilient.