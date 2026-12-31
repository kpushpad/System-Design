# Design Principles & Architect Mindset

> Sources: `Basic_notes.md`, `Training.md`, `What_Top-Tier_Software_Architects_Actually_Do_Differently.md`

## 1. Golden rules
- Monolith vs microservices are **architectural patterns**. Neither is better; choose based on requirements.
- **Every design decision must be justified by a business requirement.**
- Using the newest tools for their own sake turns a product into an experiment that may fail in production.
- No business need → no change. Otherwise it is **over-engineering**.

## 2. Core design principles
| Principle | Meaning | Use |
|---|---|---|
| **KISS** | Keep It Simple, Stupid | Prefer the simplest design that meets the NFRs |
| **YAGNI** | You Aren't Gonna Need It | Don't build for speculative needs |
| **SoC** | Separation of Concerns | Layers/modules with one responsibility each |
| **SOLID** | SRP, OCP, LSP, ISP, DIP | Class/module-level design (see `10_Interview_Prep/Low_Level_Design.md`) |
| **Dependency Rule** | Source dependencies point inward toward business policy (Clean Architecture) | Keep domain free of frameworks |
| **DRY** | Don't Repeat Yourself | Shared logic in one place, but avoid shared-DB coupling across services |

## 3. What top-tier architects do differently
Video: [Google & AWS veteran (Gregor Hohpe)](https://www.youtube.com/watch?v=F8X9_Dp3ZUk)

**Mindset: amplifier, not oracle.** Make everyone else smarter. Bad architects spew buzzwords and hoard decisions. Good architects are often invisible: things just go well.

| Trait | Notes |
|---|---|
| **Risk management** | Reduce execution risk *and* business risk (will users like it, does it make money, does it scale) |
| **Simplicity** | Separate *inherent* complexity (e.g. distribution) from *accidental* complexity you introduce. Make inherent complexity intuitive |
| **Visual thinking** | Diagrams expose contradictions words hide: a box either has a line to another box or it doesn't. Ping-pong between structured and creative thinking |
| **Expand the solution space** | Don't pick sides. Split "monolith vs microservices" into two axes (design-time modularity × runtime deployment): four quadrants, including the **modular monolith** |
| **Phantom sketch artist** | Draw out what the team already knows. Best moment: "that's wrong!" and they help redraw it |

**Hard skills:** trade-offs, observability, DDD. Refresh heuristics: "always scale out" may be wrong when one server has TBs of RAM.

**Organizational navigation**
- Earn political capital first (deliver, keep promises, be transparent), then spend it on **one big thing**.
- The "jester": no budget or headcount to protect, so you can tell uncomfortable truths.
- Executives can't poke holes in tech choices but smell gaps in reasoning. Present trade-offs, alternatives considered, and success metrics.

**AI/LLMs:** use them as an amplifier, not a substitute. Pasted LLM output either makes you replaceable or collapses after two questions.
