# ArogyaMitraa (`arogyamitraa`)

A React + TypeScript + Vite web application for health and wellness workflows, configured with Vitest for unit testing and shadcn/ui components.

> **Status:** Active frontend application (`npm run build` and `npm test` verified passing; `npm run lint` has pre-existing scaffold lint errors).

---

## Table of Contents

- [Overview](#overview)
- [Routes & Stack](#routes--stack)
- [Project Structure](#project-structure)
- [Setup & Run](#setup--run)
- [Verification](#verification)
- [Known Limitations](#known-limitations)
- [Attribution](#attribution)

---

## Overview

`arogyamitraa` is a single-page React + TypeScript application (`/` -> `src/pages/Index.tsx`, `*` -> `src/pages/NotFound.tsx`) built with Vite, Tailwind CSS, and Radix/shadcn UI components, with Vitest configured for testing (`npm test`).

---

## Routes & Stack

| Route | Component | Purpose |
|---|---|---|
| `/` | `src/pages/Index.tsx` | Primary application view |
| `*` | `src/pages/NotFound.tsx` | 404 fallback page |

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui
- **Testing:** Vitest (`vitest run`)
- **Config:** `supabase/config.toml` present

---

## Project Structure

```text
arogyamitraa/
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   │   ├── Index.tsx
│   │   └── NotFound.tsx
│   ├── App.tsx
│   └── main.tsx
├── supabase/config.toml
├── package.json
└── README.md
```

---

## Setup & Run

```bash
npm ci
npm run dev
```

Other scripts:
```bash
npm run build
npm test
npm run lint
```

---

## Verification

Verified on Node `v22.14.0`:
- `npm ci` — **Passed**
- `npm run build` — **Passed** (`dist/` built in `17.42s`)
- `npm test` (`vitest run`) — **Passed** (`1` test file, `1` test passed)
- `npm run lint` — **Pre-existing failure** (`5` errors, `8` warnings, including `@typescript-eslint/no-require-imports` in `tailwind.config.ts`)

---

## Known Limitations

- Pre-existing ESLint errors remain in `tailwind.config.ts` and generated UI components.

---

## Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
