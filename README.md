# Learn Engineering Judgment

An Indonesian-language website: Keputusan dan kerja tim. Each chapter provides a concise explanation, small runnable examples together with their expected output, and a summary.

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
| `getting-started/` | Membingkai Masalah, Menggali Kebutuhan dengan Pertanyaan Tepat |
| `review/` | Mereview Kode dengan Berguna, Memberi Umpan Balik yang Diterima |
| `decisions/` | Catatan Keputusan Arsitektur (ADR), Matriks Trade-off, Keputusan yang Bisa Dibalik dan yang Sulit Dibalik |
| `estimation/` | Estimasi yang Jujur, Memotong Cakupan, Memutuskan Soal Utang Teknis |
| `writing/` | Tulisan Teknis yang Dibaca, Deskripsi Pull Request yang Membantu Reviewer, Update Status yang Jelas |
| `ai/` | Mendelegasikan Kerja ke AI Agent, Bertanggung Jawab atas Hasil AI, Memverifikasi Klaim Agent |

The order of chapters in the sidebar is controlled by `sidebar.order` in each file's frontmatter.

## Deploying to GitHub Pages

1. Push this repository to GitHub under the name **`learn-engineering-judgment`**. The name must match `base` in `astro.config.mjs`.
2. In the repository settings, go to **Settings > Pages > Build and deployment** and set **Source** to **GitHub Actions**.
3. Every push to the `main` branch runs `.github/workflows/deploy.yml`, and the site is published at `https://ko-learn.github.io/learn-engineering-judgment/`.
