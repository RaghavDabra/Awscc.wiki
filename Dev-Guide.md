# Developer Guide — AWS Cloud Club Website

A practical guide for junior engineers on what to edit, what not to touch, and how the project is structured.

---

## Getting Started

```bash
npm install       # install all dependencies (run once)
npm run dev       # start local dev server at http://localhost:5173
npm run build     # build for production → outputs to dist/
npm run preview   # preview the production build locally
```

Always run `npm run dev` while making changes so you can see updates live in the browser.

---

## Project Structure

```
aws-cloud-club/
├── src/
│   ├── App.tsx                    → Router and app shell
│   ├── main.tsx                   → Entry point (don't touch)
│   ├── index.css                  → Global theme and colours
│   ├── assets/
│   │   └── scene.spline           → The 3D Spline robot scene
│   ├── pages/
│   │   └── home/
│   │       ├── index.tsx          → Page layout — lists all sections in order
│   │       ├── Hero.tsx           → 3D hero section
│   │       ├── About.tsx          → Focus areas cards
│   │       ├── WhatWeDo.tsx       → Activity cards
│   │       ├── ClubAims.tsx       → Club mission items
│   │       ├── Team.tsx           → Committee member cards
│   │       ├── Events.tsx         → Event listing cards
│   │       ├── JoinForm.tsx       → Signup form
│   │       └── Footer.tsx         → Footer with links
│   └── components/
│       ├── layout/
│       │   └── Navbar.tsx         → Top navigation bar
│       └── ui/                    → Shadcn component library (DO NOT EDIT)
├── public/                        → Static assets served as-is
├── index.html                     → HTML entry point (don't touch)
├── vite.config.ts                 → Build config (don't touch)
├── tsconfig.json                  → TypeScript config (don't touch)
└── package.json                   → Dependencies list
```

---

## What You SHOULD Edit

### 1. Club Name, Tagline, CTA Buttons
**File:** `src/pages/home/Hero.tsx`

```tsx
// Change the heading
<h1>AWS Cloud Club</h1>

// Change the tagline
<p>Learn Cloud. Build Real Projects. Connect with Industry.</p>

// Change button text or links
<a href="#join">Join the Club</a>
<a href="#events">Explore Events</a>
```

---

### 2. Navigation Links
**File:** `src/components/layout/Navbar.tsx`

Find the `links` array near the top and edit the names or hrefs:

```tsx
const links = [
  { name: 'About',      href: '#about' },
  { name: 'Activities', href: '#activities' },
  { name: 'Team',       href: '#team' },
  { name: 'Events',     href: '#events' },
  { name: 'Join',       href: '#join' },
];
```

The `href` values are anchor links — they must match the `id` attribute on each section.

---

### 3. About Section — Focus Areas
**File:** `src/pages/home/About.tsx`

Edit the `focusAreas` array:

```tsx
const focusAreas = [
  {
    icon: Cloud,
    label: 'AWS & Cloud Computing',
    desc: 'Your description here...'
  },
  // add or remove items here
];
```

Available icons come from `lucide-react`. Browse them at [lucide.dev](https://lucide.dev).

---

### 4. What We Do — Activity Cards
**File:** `src/pages/home/WhatWeDo.tsx`

Edit the `activities` array. Each item has:

```tsx
{
  icon: BookOpen,        // lucide-react icon
  title: 'Workshops',
  description: 'Your text...',
  tags: ['AWS', 'Hands-on', 'Weekly'],  // small badge labels
  // colour fields — keep as-is unless redesigning
}
```

---

### 5. Club Aims
**File:** `src/pages/home/ClubAims.tsx`

Edit the `aims` array:

```tsx
const aims = [
  {
    icon: Hammer,
    title: 'Hands-On Learning',
    description: 'Your description...',
  },
  // up to 4 items recommended
];
```

Also update the stats line below the heading:
```tsx
<span>50+ active members</span>
<span>University of Melbourne</span>
```

---

### 6. Team Members
**File:** `src/pages/home/Team.tsx`

Edit the `team` array — one object per person:

```tsx
const team = [
  {
    name: 'Agam Johal',
    role: 'President',
    initials: 'AJ',
    color: 'from-cyan-500 to-blue-600'    // gradient for the avatar
  },
  // add or remove people here
];
```

**Changing avatar colours:** Use any Tailwind gradient combination.
Common options:
- `from-cyan-500 to-blue-600`
- `from-violet-500 to-purple-700`
- `from-emerald-500 to-teal-700`
- `from-pink-500 to-rose-700`
- `from-orange-500 to-amber-700`

---

### 7. Events
**File:** `src/pages/home/Events.tsx`

Edit the `events` array — one object per event:

```tsx
const events = [
  {
    type: 'Workshop',             // shown as a badge
    typeColor: 'text-cyan-400 bg-cyan-500/10 border-cyan-500/20',
    title: 'Your Event Title',
    date: 'May 15, 2025',
    time: '6:00 PM – 8:30 PM',
    location: 'Your venue',
    desc: 'Short description of the event.',
  },
];
```

**Event type colours:**
- Workshop → `text-cyan-400 bg-cyan-500/10 border-cyan-500/20`
- Hackathon → `text-violet-400 bg-violet-500/10 border-violet-500/20`
- Networking → `text-emerald-400 bg-emerald-500/10 border-emerald-500/20`
- Speaker → `text-orange-400 bg-orange-500/10 border-orange-500/20`

---

### 8. Join Form Fields
**File:** `src/pages/home/JoinForm.tsx`

To add a real form submission (e.g. to a Google Form or your own API), find the `onSubmit` function:

```tsx
function onSubmit(values: FormValues) {
  setLoading(true);

  // REPLACE THIS with a real API call:
  setTimeout(() => {
    setLoading(false);
    setSubmitted(true);
  }, 1500);

  // Example: send to your backend
  // fetch('/api/join', {
  //   method: 'POST',
  //   headers: { 'Content-Type': 'application/json' },
  //   body: JSON.stringify(values),
  // }).then(() => setSubmitted(true));
}
```

---

### 9. Footer — Email and Social Links
**File:** `src/pages/home/Footer.tsx`

Update the email:
```tsx
<a href="mailto:awscloudclubunimelb@gmail.com">
  awscloudclubunimelb@gmail.com
</a>
```

Update social links (find by `aria-label`):
```tsx
<a href="https://www.linkedin.com/company/YOUR-PAGE" ...>
<a href="https://www.instagram.com/YOUR-HANDLE" ...>
<a href="https://github.com/YOUR-ORG" ...>
<a href="https://linktr.ee/YOUR-HANDLE" ...>
```

---

### 10. Site Colours
**File:** `src/index.css`

The entire colour theme is controlled by CSS variables at the top of this file:

```css
:root {
  --primary: 190 100% 50%;     /* electric cyan — the accent colour */
  --background: 240 10% 4%;    /* near-black page background */
  --foreground: 210 40% 98%;   /* near-white text */
  --card: 240 10% 6%;          /* slightly lighter card background */
  --muted-foreground: 210 40% 65%;  /* grey secondary text */
}
```

Colours use the format `HUE SATURATION LIGHTNESS` (HSL).
- To make the accent **blue**: change `190 100% 50%` to `217 90% 60%`
- To make the accent **purple**: change to `270 80% 65%`
- To make the background lighter: increase the last number in `--background`

---

## What You Should NOT Edit

| File / Folder | Why |
|---|---|
| `src/components/ui/` | Shadcn UI library — pre-built, do not modify |
| `src/main.tsx` | App entry point — no reason to touch this |
| `index.html` | HTML shell — leave as-is |
| `vite.config.ts` | Build configuration — only touch if you know Vite |
| `tsconfig.json` | TypeScript configuration — leave alone |
| `package.json` | Dependencies — only add packages via `npm install`, never edit manually |
| Framer Motion `variants` objects | Animation config — safe to delete `initial/animate/transition` props but don't restructure |

---

## Adding a New Section

1. Create a new file: `src/pages/home/MySectionName.tsx`

Use this template:

```tsx
import { motion } from 'framer-motion';
import { useInView } from 'framer-motion';
import { useRef } from 'react';

export function MySectionName() {
  const ref = useRef(null);
  const isInView = useInView(ref, { once: true, margin: '-100px' });

  return (
    <section id="my-section" className="relative py-32">
      <div className="container mx-auto px-6 max-w-6xl">
        <motion.div
          ref={ref}
          initial={{ opacity: 0, y: 30 }}
          animate={isInView ? { opacity: 1, y: 0 } : {}}
          transition={{ duration: 0.7 }}
        >
          <h2 className="text-4xl font-bold text-gradient mb-6">
            My Section Title
          </h2>
          <p className="text-white/60">Content goes here...</p>
        </motion.div>
      </div>
    </section>
  );
}
```

2. Import and add it to `src/pages/home/index.tsx`:

```tsx
import { MySectionName } from "./MySectionName";

// Add inside the return:
<MySectionName />
```

3. Add a nav link in `Navbar.tsx` if needed:
```tsx
{ name: 'My Section', href: '#my-section' }
```

---

## Adding a Nav Link to a New Section

1. The section must have a matching `id` attribute:
```tsx
<section id="my-section" ...>
```

2. Add the link to the `links` array in `Navbar.tsx`:
```tsx
{ name: 'My Section', href: '#my-section' }
```

---

## Common Mistakes to Avoid

| Mistake | What Happens | Fix |
|---|---|---|
| Editing files in `components/ui/` | Breaks shadcn components globally | Revert the file |
| Running `npm run build` with TypeScript errors | Build fails with red error output | Fix the error it points to first |
| Deleting a closing `</div>` or `</section>` | Page renders broken or blank | Check brackets — use VS Code's bracket matching |
| Changing `vite.config.ts` base path | Site loads blank after deploy | Revert `vite.config.ts` |
| Editing `package.json` version numbers manually | Breaks installs | Use `npm install package-name` instead |
| Forgetting `npm run build` before deploying | Old version goes live | Always build first |

---

## Useful VS Code Extensions

Install these to make editing easier:

- **Tailwind CSS IntelliSense** — autocomplete for class names
- **ES7+ React/Redux/React-Native snippets** — React shortcuts
- **Prettier** — auto-format on save
- **Error Lens** — shows TypeScript errors inline

---

## Quick Reference

| Task | Command |
|---|---|
| Start development server | `npm run dev` |
| Build for production | `npm run build` |
| Preview production build | `npm run preview` |
| Install a new package | `npm install package-name` |
| Check for type errors | `npx tsc --noEmit` |
