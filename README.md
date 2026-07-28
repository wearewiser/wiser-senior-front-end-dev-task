# Wiser Frontend Task — Figma to Build (Pixel Perfect + Functional)

Thanks for taking the time to do this frontend exercise.

The goal of this task is to assess how you translate a Figma design into a clean, accurate, functional frontend build — covering layout, spacing, typography, data fetching, and attention to detail.

---

## 🧩 Task

👉 **[View the Figma design here](https://www.figma.com/design/3EZV6GR1RwDd6YlJBvBtrS/FED---TASK?node-id=0-1&t=DsKb8uM2zJ2DVmjb-1)**. Please let us know if you'd prefer edit access before starting the task. Ensure you click **'Present'** in Figma for a preview of the pages hover states and animations.

Your job is to build this UI as closely as possible in **Next.js**, matching the design pixel-perfectly and wiring it up to real data.

---

## ✅ What to build

Build:

- A **Hero** component that renders a h1, body, image and a **functional search bar**
  - The hero image can be exported directly from the Figma file
  - The search bar should filter the job listing (e.g. by title, team, or location)
- A **Job Listing** component that renders multiple rows
  - Fetches job data from the API **not** mock data (see below)
  - Handles **loading** and **error** states
- A **Job Row** component that matches the Figma layout
- Each row should include:
  - Job title
  - Team
  - Brand/logo placeholder text
  - Location
  - “View job” button/link
- Hover interactions on interactive elements (rows, buttons, links), matching the Figma states where shown.

---

## 🔌 Data source

Fetching real job data from the following API is **required**:

```
https://test.madebywiser.com/next/v1/vacancies
```

You’ll need to define your own types and map/adapt the response fields to whatever shape your components need, and decide how to handle any fields that are missing or empty. Note any assumptions you make about this mapping in your README (see below).

---

## 🗂 Where to work

The starter project is already set up.

Components are organised using **atomic design** (`atoms` / `molecules` / `organisms`). You’ll mainly be editing:

- `app/components/organisms/Hero/Hero.tsx`
- `app/components/organisms/JobListing/JobListing.tsx`
- `app/components/molecules/JobRow/JobRow.tsx`
- `app/components/atoms/Button/Button.tsx`
- `app/components/organisms/Hero/Hero.module.scss`
- `app/components/organisms/JobListing/JobListing.module.scss`
- `app/components/molecules/JobRow/JobRow.module.scss`
- `app/components/atoms/Button/Button.module.scss`

`Button` is provided as a starting atom (e.g. for “View job” and the search bar), `JobRow` as a molecule, and `Hero`/`JobListing` as organisms. If you find yourself repeating other markup (e.g. a tag or heading style), pull it out into its own component under `app/components/atoms/` rather than duplicating it — we’re looking for sensible use of the atomic hierarchy, not just the folder names.

You’re free to add new files as needed — e.g. atoms, a data-fetching hook/service, types, or test files.

---

## 🎯 What we’re looking for

This task covers both design accuracy and engineering judgement:

- Grid/alignment (ensure Figma layout guides are on and followed)
- Spacing (padding, margins, gaps)
- Typography hierarchy
- Button styling and hover interactions
- Responsiveness — the design includes a mobile layout, and we expect this to be polished
- Accessibility — sensible semantic HTML, keyboard support, and ARIA where appropriate
- Clean, readable component structure
- A sensible data-fetching approach, with loading and error states handled
- Sensible handling of missing/empty fields (schema validation, e.g. zod/yup)
- A functional search/filter experience
- Unit tests — prioritised on the logic side (e.g. job search/filter), plus at least one component
- Clear reasoning in your README (see below)

Feel free to stick with system fonts — no need to match the exact typeface.

### ✨ Optional extras (not required)

- Favourite functionality
- A navigation bar (only needed if you’re adding the favourite functionality)

---

## 🤖 Use of AI

Using AI tools (Copilot, ChatGPT, Claude, etc.) is completely fine — they’re part of a modern frontend workflow and we use them too.

What we’re **not** looking for is the task pasted wholesale into an AI with the output submitted untouched. You should understand every line you submit and be able to justify the decisions behind it — the README write-up below is where you demonstrate that thinking, and if you progress to the next stage we’ll ask you to walk us through your code and reasoning.

In short: use AI to help you build and learn, not to build the whole thing for you.

---

## 📝 In your README

Please add a short section to your README explaining your thinking, not just what you built:

- Your **data fetching approach** — where it lives, how loading/error states are handled, and why you structured it that way
- Your **component structure** and any notable architectural decisions
- **Accessibility considerations** you made
- Any **assumptions** you made — e.g. about the API response shape, missing/empty fields, or search behaviour
- **Trade-offs** you made given the time constraint, and what you’d improve or do differently to productionise this

This helps us understand how you think, not just how you code.

---

## ⏱ Time expectation

Please spend no more than **60-120 minutes**.

We’d rather see a smaller piece done really well than lots of unfinished extras.

---

## ▶️ Running the project

Install dependencies:

```bash
npm install
```

Start the dev server:

```bash
npm run dev
```

---

## 📤 Submission

Follow the instructions in order to complete the test and push your changes back to your fork. Spend no longer than 2 hours doing the initial task and extended tasks.

Send us the URL of your fork or a Vercel deployment (no zip files) and ensure we can access it.
