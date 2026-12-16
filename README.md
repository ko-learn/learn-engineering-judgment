# Learn Engineering Judgment

An English-language website: Keputusan dan kerja tim. Each chapter provides a concise explanation, small runnable examples together with their expected output, and a summary.

Built with [Astro](https://astro.build) and [Starlight](https://starlight.astro.build). The site is published at https://ko-learn.github.io/learn-engineering-judgment/.

## Running locally

```bash
npm install
npm run dev             # http://localhost:4321/learn-engineering-judgment/
npm run build           # output in dist/
npm run preview
npm run lint            # checks the lessons (structure, length, register, links)
npm run check:examples  # runs the examples in the lessons and compares their output
```

`check:examples` requires Node.js 22.13 or later and Bash.

## Content structure

The lessons are located in `src/content/docs/`, with one folder per section:

| Folder | Topics |
|---|---|
| `getting-started/` | Framing the Problem, Digging Out Requirements with the Right Questions |
| `review/` | Reviewing Code Usefully, Giving Feedback That Gets Accepted |
| `decisions/` | Architecture Decision Records (ADR), The Trade-off Matrix, Reversible and Hard-to-Reverse Decisions |
| `estimation/` | Honest Estimates, Slicing the Scope, Deciding About Technical Debt |
| `writing/` | Technical Writing That Gets Read, Pull Request Descriptions That Help Reviewers, Clear Status Updates |
| `ai/` | Delegating Work to AI Agents, Owning What the AI Produces, Verifying an Agent's Claims |

The order of chapters in the sidebar is controlled by `sidebar.order` in each file's frontmatter.

## Deploying to GitHub Pages

1. Push this repository to GitHub under the name **`learn-engineering-judgment`**. The name must match `base` in `astro.config.mjs`.
2. In the repository settings, go to **Settings > Pages > Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to the `main` branch runs `.github/workflows/deploy.yml`, and the site is published at `https://ko-learn.github.io/learn-engineering-judgment/`.
