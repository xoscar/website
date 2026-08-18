# Oscar R. Reyes — Personal Website

Personal portfolio and interactive experiments, built with Next.js. Live at **[oscarreyes.me](https://www.oscarreyes.me/)**.

The site is a minimal landing page with links to work and writing, plus a growing collection of demos that explore observability, AI, and developer tooling.

## Features

- **Portfolio home** — Name, role, and tech focus with links to [LinkedIn](https://www.linkedin.com/in/oscar-rreyes/), [GitHub](https://github.com/xoscar), [Medium](https://medium.com/@oscar-reyes), and resume.
- **Experiments lab** — Standalone demos under `/experiments`, each exploring a specific idea in depth.
- **Explain My Trace** — Upload a Jaeger or Tempo OpenTelemetry trace and get a human-readable breakdown: service map, detected errors, stack traces, and insights. Powered by [`@oscar-js/explain-my-trace`](https://www.npmjs.com/package/@oscar-js/explain-my-trace) and OpenAI.

## Tech Stack

| Layer | Tools |
| --- | --- |
| Framework | [Next.js 15](https://nextjs.org/) (App Router) |
| UI | React 18, SCSS Modules |
| Data fetching | [TanStack React Query](https://tanstack.com/query) |
| Observability demo | OpenTelemetry, Jaeger, Tempo |
| Testing | [Playwright](https://playwright.dev/) |
| Runtime | Node.js 24+ |

## Getting Started

### Prerequisites

- Node.js **24.x** (see `.node-version`)
- An [OpenAI API key](https://platform.openai.com/) — required for the Explain My Trace experiment

### Install and run

```bash
git clone https://github.com/xoscar/website.git
cd website
npm install
```

Copy the environment template and add your API key:

```bash
cp .env.template .env
# Edit .env and set OPENAI_API_KEY
```

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The home page is at `/`, experiments at `/experiments`, and Explain My Trace at `/experiments/explain-my-trace`.

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm run test:e2e` | Run Playwright tests (defaults to production) |
| `npm run test:e2e:ui` | Playwright interactive UI |
| `npm run test:e2e:headed` | Playwright with visible browser |
| `npm run test:e2e:report` | Open the HTML test report |

## Project Structure

```
app/
  page.tsx                          # Portfolio home
  layout.tsx                        # Root layout, fonts, React Query provider
  trace/route.ts                    # API route — trace explanation
  experiments/
    page.tsx                        # Experiments index
    explain-my-trace/page.tsx       # Explain My Trace demo
components/
  DragAndDrop/                      # File upload for trace JSON
  Explanation/                      # Rendered trace analysis
  Select/                           # Vendor format picker (Jaeger / Tempo)
  ReactQueryProvider/               # Client-side query client
gateways/
  Trace.gateway.ts                  # Client → /trace API
  Slack.gateway.ts                  # Optional Slack webhook helper
e2e/                                # Playwright end-to-end tests
```

## Testing

E2E tests run against production by default (`https://www.oscarreyes.me/`). To test locally:

```bash
BASE_URL=http://localhost:3000 npm run test:e2e
```

Or uncomment the `webServer` block in `playwright.config.ts` to start the dev server automatically. See [`e2e/README.md`](e2e/README.md) for full details.

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `OPENAI_API_KEY` | Yes (for Explain My Trace) | OpenAI API key for trace analysis |
| `SLACK_WEBHOOK` | No | Slack incoming webhook URL |

## Deployment

The site is deployed on [Vercel](https://vercel.com/). Set `OPENAI_API_KEY` in your project environment variables before deploying — the Explain My Trace API route depends on it.

```bash
npm run build
npm run start
```

## Author

**Oscar R. Reyes** — Fullstack Lead Software Engineer

- Website: [oscarreyes.me](https://www.oscarreyes.me/)
- GitHub: [@xoscar](https://github.com/xoscar)
- LinkedIn: [oscar-rreyes](https://www.linkedin.com/in/oscar-rreyes/)

## Fun fact

This README was slightly edited at random.
