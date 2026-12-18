# Next.js — University Examination Answer Sheet

A complete, exam-ready Next.js study guide containing **50 structured questions and answers** (**3-mark** and **6-mark** formats), **21 visual architecture & flow diagrams**, code examples, comparison tables, and a **Final Revision Kit**.

> **Open the full guide:** [NextJS_University_Exam_Answers.md](./NextJS_University_Exam_Answers.md)

---

## What Is Inside

| Section | Topics Covered | Questions |
|---|---|---|
| **Part 1 — Foundations** | Next.js vs React, SPA challenges, project structure, App Router vs Pages Router, dynamic/catch-all routes, route groups, `<Link>`, layouts | Q1 – Q13 |
| **Part 2 — Rendering and Data** | Server vs Client Components, `"use client"`, `loading.tsx` / `error.tsx` / `not-found.tsx`, `<Suspense>`, parallel fetching, CSR / SSR / SSG / ISR, `generateStaticParams`, caching layers & revalidation | Q14 – Q28 |
| **Part 3 — Forms and Backend** | Client vs server validation, React Hook Form, Zod schemas, Server Actions, `useActionState`, Route Handlers, HTTP status codes, CRUD APIs | Q29 – Q38 |
| **Part 4 — Authentication and State** | Authentication vs authorization, secure cookies, session vs JWT auth, local vs global state, Zustand | Q39 – Q43 |
| **Part 5 — Advanced and Production** | `next/image`, `next/font`, code splitting (`next/dynamic`), Metadata API, `sitemap.ts`, `robots.ts`, Open Graph, Next.js 16 `proxy.ts` | Q44 – Q50 |
| **Final Revision Kit** | Key definitions, quick comparisons, diagram index, syntax & API cheat sheet, common mistakes, last-minute checklist, exam writing strategy | — |

---

## Repository Structure

```text
NextJS_ANSWER/
├── README.md                              # Repository overview and navigation
├── NextJS_University_Exam_Answers.md      # Complete 50-question exam answer guide
└── nextjs-diagrams/                       # 21 high-resolution PNG diagrams (Q3–Q50)
```

---

## Diagram Rendering

All 21 diagrams are pre-rendered as high-DPI PNGs in [`./nextjs-diagrams/`](./nextjs-diagrams/) and embedded as block-level `<p><img></p>` elements in [`NextJS_University_Exam_Answers.md`](./NextJS_University_Exam_Answers.md), so they render cleanly on GitHub, VS Code, Obsidian, and PDF exports without overlapping surrounding text.

---

## How to Use for Exam Preparation

1. Read the **bold definition** at the start of each answer.
2. Study the **diagram** to remember the request/data flow.
3. Review the **numbered points**, **comparison table**, and **code example**.
4. Use the **Final Revision Kit** at the end of [`NextJS_University_Exam_Answers.md`](./NextJS_University_Exam_Answers.md) for quick revision before the exam.
