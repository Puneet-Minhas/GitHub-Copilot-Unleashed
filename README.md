# 🚀 GitHub Copilot Power-Up Challenge

Most of us already use Copilot to write code. Today we go further — **we teach Copilot new tricks**. Across three hands-on challenges, you'll customise Copilot, wire it into your repo's lifecycle, and build something that talks to it from the outside. Pick one challenge, pick all three, or team up — by the end of the session, every team demos a working artefact.

---

## 🎯 The Format

- **Duration:** ~2 hours of build time, 30 min for demos
- **Team size:** Solo or pairs (pairs strongly encouraged)
- **Pick your lane:** Three challenges, three difficulty curves. Choose one or more based on your interests and experience.
- **Definition of "done":** A working artefact in a branch + a 2-minute show-and-tell
- **Bring:** A laptop with VS Code, GitHub Copilot enabled, and a sandbox repo you can experiment in

---

## 🥊 Challenge 1 — *"Teach Copilot Something New"*

### Build a Custom Skill

**Mission:** Create a GitHub Copilot **Skill** — a self-contained folder of instructions and assets that Copilot can invoke on demand. Make it solve a real pain point you've hit in your codebase (e.g., scaffolding a new feature module, generating Jest tests for a React component, reviewing accessibility on a PR).

**Why it matters:** Skills are the cleanest way to turn "the way *we* build things" into something Copilot understands automatically. No more pasting the same context into chat every time.

**Starter kit:**

- Browse the **[awesome-copilot skills directory](https://awesome-copilot.github.com/skills/)** for inspiration and structure (it's the canonical community library).
- Skim a couple of real skills to see the `SKILL.md` pattern, frontmatter, and how assets are bundled.
- Try `copilot plugin install <skill-name> @awesome-copilot` to see one in action before you build yours.
- Read more about skills in the docs: 
  - **[Use Agent Skills in VS Code](https://code.visualstudio.com/docs/copilot/customization/agent-skills)**
  - **[Skills - Getting Started](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)**

**Done looks like:** A working skill in your repo's `.github/skills/` (or equivalent), triggered live in front of the room, producing useful output.

---

## ⚙️ Challenge 2 — *"Set It and Forget It"*

### Ship an Agentic Workflow

**Mission:** Deploy a **GitHub Agentic Workflow** — an AI-powered GitHub Action written in markdown that runs autonomously on a schedule or trigger. Make it do something genuinely useful for the team:  triage stale issues, daily repo status, or coach the CI when it goes red.

**Why it matters:** This is where Copilot stops being a coding assistant and starts being a *teammate* that opens issues, reviews PRs, and keeps the lights on while you sleep.

**Starter kit:**

- Browse the **[githubnext/agentics](https://github.com/githubnext/agentics)** — a sample pack of agentic workflows.
- High-impact picks to remix:
  - 🏥 **CI Doctor** — investigates failing builds automatically
  - 📦 **Dependabot PR Bundler** — combines dependency updates into a single PR
  - 🧪 **Daily Test Improver** — finds under-tested code and adds tests
  - 📊 **Daily Team Status** — turns repo activity into a readable summary
  - 🔍 **Repo Ask** — a `/repo-ask` command for the repo
- Install the gh-aw extension (`gh extensions install github/gh-aw`) to compile and run workflows.


**Done looks like:** A green workflow run on your repo, with the agent visibly doing the thing — opening an issue, posting a comment, or filing a PR.

---

## 🛠️ Challenge 3 — *"Copilot, Meet Your New App"*

### Build with the GitHub Copilot SDK

**Mission:** Use the **GitHub Copilot SDK** to integrate the Copilot Agent into building something interesting like an app. The SDK ships for Python, TypeScript, Go, .NET, and Java. A Rust SDK is also available in technical preview.

**Why it matters:** This is the door to embedding Copilot's reasoning into your own product surfaces. Internal tools, customer-facing assistants, ops dashboards — anywhere a developer-grade AI would be useful.

**Starter kit:**

- Repo: **[github/copilot-sdk](https://github.com/github/copilot-sdk)** — multi-language SDK source + docs.
- Recipes: **[awesome-copilot Cookbook → copilot-sdk](https://github.com/github/awesome-copilot/tree/main/cookbook/copilot-sdk)** — copy-paste examples for .NET, Go, Java, Node.js, and Python covering session management, file ops, error handling.
- Pick a recipe in your language and get it running end-to-end before you customise.



**Stretch goals:**

- Add streaming responses with proper delta event handling
- Persist sessions so users can resume conversations
- Wire in tool-use so the agent can hit a real retail API

**Done looks like:** A runnable demo on localhost showing your app having a real conversation with a Copilot agent.

---

## 🏆 Demo & Judging

After build time, every team gets **2 minutes** to show:

1. **What you built** (live demo, not slides)
2. **What broke** (we learn more from the bugs)
3. **What you'd ship next** if you had another day

Informal judging categories:

- 🎨 **Most Creative Use Case**
- 🔧 **Most Likely to Actually Ship**
- 🤯 **Biggest "I Didn't Know Copilot Could Do That"**
- 🐛 **Best Demo Recovery** (because something always breaks live)

---

## 📚 Cheat-Sheet Resources

| What | Where |
|------|-------|
| Skills, agents, instructions, hooks library | [github.com/github/awesome-copilot](https://github.com/github/awesome-copilot) |
| Searchable web browser for the above | [awesome-copilot.github.com](https://awesome-copilot.github.com) |
| Agentic Workflows sample pack | [github.com/githubnext/agentics](https://github.com/githubnext/agentics) |
| Copilot SDK (all languages) | [github.com/github/copilot-sdk](https://github.com/github/copilot-sdk) |
| SDK recipes & runnable examples | [awesome-copilot/cookbook](https://github.com/github/awesome-copilot/tree/main/cookbook) |
| VS Code Copilot customisation docs | [code.visualstudio.com](https://code.visualstudio.com/docs/copilot/overview) |

---

## 💡 A Few Pro Tips Before You Start

1. **Read one example end-to-end before you write your own.** All three challenges have copy-paste-able starting points — don't fight a blank file.
2. **Keep scope tiny.** A skill that does one thing brilliantly beats a skill that does five things vaguely. Same for workflows and SDK apps.
3. **Let Copilot help you build with Copilot.** Yes, ask Copilot to help write your skill, your workflow markdown, your SDK code. That's the whole point.
4. **Demo the gnarly part.** Anyone can demo a happy path — show us the edge case you handled.

---

**Ready? Pick your challenge, grab a partner, and let's see what you ship.** 🛠️
