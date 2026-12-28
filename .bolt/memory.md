# Project memory

## Product intent & audience

- Landing page / marketing site with hero section (`app/page.tsx` → `components/hero-section.tsx`) built in Next.js App Router.
- Site targets a general web audience; polished, production-quality presentation matters.

## Brand personality & voice

- Modern, elegant feel: soft, animated blue ambient background blobs (blue-500 tones, ~10% opacity radial gradients with blur-3xl) suggest a tech/product brand.

## Visual design & UX direction

- Hero uses a layered composition: `Header` + full-screen hero (`min-h-screen`), `id="home"` anchor.
- Ambient decorative elements: 5 floating blurred orbs animated via Framer Motion (`motion.div` with `animate={{x:[...], y:[...]}}` loops), positioned absolutely with percentage offsets in an `-z-10 overflow-hidden` container.
- Aesthetic leans toward subtle motion/atmosphere over hard graphics; shadcn/ui + Tailwind styling.

## Decisions, constraints & rationale

- Hydration mismatch error was caused by `Math.random()` generating blob positions differently on server vs client; replaced with fixed pre-defined positions while keeping the Framer Motion floating animation.
- Rule established: never use random values in server-rendered markup — use deterministic constants (or generate randoms in client-only effects) to avoid "extra attributes from the server" hydration errors.

## Open questions & assumptions

- Framer Motion (motion) is used for hero animations; confirm whether it's an approved dependency beyond the shadcn/Tailwind/Lucide baseline.
- Check other components for similar non-deterministic rendering patterns (dates, randoms) that could break hydration.