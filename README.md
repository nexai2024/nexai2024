# David Parker

Software engineer. I build full-stack web apps in NextJS TypeScript, mostly with Prisma,
Postgres, Resend, Stripe, Redis and with AI coding agents.

## My agent setup

I set up the agent before I set up the task. Every project keeps its agent config in the
repo, next to the code:

- Rules and skills live in `.claude/`, `.cursor/`, `.agents/` and `.devin/` — see
  [Roomkey](https://github.com/nexai2024/stros) for an example (a Prisma skill, project
  rules, the works).
- The agent reads those files first, so the stack and the conventions are the same
  whichever agent or model I run.
- My daily drivers are Claude, Gemini, FreeLLMAPI, Greta. Design with Greta, scaffold and
  first pass coding done by FreeLLMAPI with QA performed by Gemini or Claude and systems regression
  done by Claude.

How a change usually happens: I write the spec and the constraints, the agent writes the
diff, I run the build and the typecheck and try the real flow, then I read the diff
myself against the spec. Reading the diff is the last step and the smallest one — most
of the work is in the setup and the checks.

## Projects

- **[Roomkey](https://github.com/nexai2024/stros)** — Wi-Fi QR capture and
  repeat-booking tools for small short-term rental hosts. Next.js App Router, Postgres +
  Prisma, Stripe, Resend, iCal sync. Built with the agent setup above checked in.
- **[ScamShield](https://github.com/nexai2024/scamshield)** — scam and fraud checks for
  messages, emails and texts. Next.js 15, Clerk, Stripe, OpenAI analysis API, browser
  extension.
- **[Vantage](https://github.com/nexai2024/ss-vantage)** - Evidence based ideation and SaaS
  app market validation. From ideation to project plan under 1 app.
- **[CreatorVault](https://github.com/nexai2024/CreatorVault-Marketplace)** — marketplace
  and license-key dashboard for digital creators. React + Vite, Express 5, Drizzle,
  Postgres. Working prototype.

## Stack

TypeScript · JavaScript · Python · Go · React · Next.js · Node · Express · Postgres ·
Prisma · Drizzle · Stripe

## Contact

- LinkedIn: https://linkedin.com/in/david-parker-solopreneur
