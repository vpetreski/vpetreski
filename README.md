# Vanja Petreski

**AI-native principal software engineer.** 22 years across startups and enterprises: architecture, backend, frontend,
data, cloud, and the AI systems that now sit in the middle of all of it. I write about how that work is changing at
**[vanja.io](https://vanja.io)**.

## Selected work

| Project | What it does | How it proves it |
|---|---|---|
| **[ballast](https://github.com/vpetreski/ballast)**<br>Rust · Go · Kotlin · Elixir · five more | A simulated island where ten thousand home batteries keep the grid alive when a power station fails. Ten services, nine languages. [Live](https://ballast-grid.vercel.app) | A TLA+ model of its order protocol, eight failures you can trigger yourself, and a check of every number in the README |
| **[countersign](https://github.com/vpetreski/countersign)**<br>Python · React · Claude | A cloud-cost agent that writes change requests and changes nothing until people countersign. [Live](https://countersign-agent.vercel.app) · [Article](https://vanja.io/countersign/) | An evaluation suite that first evaluates its own graders, and a hash-chained audit log |
| **[proofloop](https://github.com/vpetreski/proofloop)**<br>Python · AnTT | Claude writes the code and the proof. You only read the spec. [Receipts](https://vpetreski.github.io/proofloop/) · [Article](https://vanja.io/anthropic-rattle/) | A proof kernel accepts it or it does not count; CI judges every proof again |
| **[cp-deep-dive](https://github.com/vpetreski/cp-deep-dive)**<br>Kotlin · Python · React | Constraint programming from first principles to a complete nurse-scheduling application. [Article](https://vanja.io/the-field-that-schedules-your-world/) | The same models in two languages, plus `cpsat-kt`, a Kotlin DSL over OR-Tools CP-SAT |
| **[squall-line](https://github.com/vpetreski/squall-line)**<br>Python · TypeScript | Truck routing that reads the weather at the moment the truck gets there. [Live](https://squall-line.vercel.app) · [Article](https://vanja.io/weather-aware-truck-routing/) | Backend, component and browser tests, and a recorded storm you can replay |
| **[openloops-mcp-lock](https://github.com/vpetreski/openloops-mcp-lock)**<br>TypeScript | A lockfile for trusted MCP servers: pin their tools, catch silent changes. [npm](https://www.npmjs.com/package/openloops-mcp-lock) · [Article](https://vanja.io/openloops-mcp-lock/) | Published from CI with npm provenance |
| **[humanlang](https://github.com/vpetreski/humanlang)**<br>English | A programming language with no compiler. [Article](https://vanja.io/programming-language-no-compiler/) | A specification and 86 language-agnostic tests that any implementation has to pass |

More: [emporium](https://github.com/vpetreski/emporium) (Java 25, Spring Boot 4, PostgreSQL, React) ·
[fuel-route-api](https://github.com/vpetreski/fuel-route-api) (Django, optimal fuel stops,
[article](https://vanja.io/cheapest-way-across-america/)) ·
[easy-normal-dad](https://github.com/vpetreski/easy-normal-dad) (a browser game,
[play it](https://easy-normal-dad.vercel.app))

## How I work

- **Make it provable.** A claim in a README links to the test, the measurement or the proof behind it.
- **Write the decision down.** Architecture records say what was rejected and what would change my mind.
- **Agents build, evidence decides.** Work is done when a test, a verifier or a proof says so, never because a model does.

[vanja.io](https://vanja.io) · [LinkedIn](https://www.linkedin.com/in/vpetreski)
