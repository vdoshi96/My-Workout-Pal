# My Workout Pal

**Shelved on December 22, 2026.** The Studio Pals release includes onboarding, a guest trial, and workout logging. Production migration `0008` ran in October. The last development snapshot, `27ec704`, includes two subsequent dependency updates. See the [release record](docs/context/STATUS.md).

## Resume development

1. Run `git clone https://github.com/vdoshi96/My-Workout-Pal.git` and `cd My-Workout-Pal`.
2. Use Node.js 24 and pnpm 11.19.0. Run `pnpm install --frozen-lockfile`. Create `.env.local` from `.env.example` with development Firebase and Neon credentials. Keep secrets out of Git.
3. Run `pnpm dev` and try the guest flow. Check sign-in and workout recovery with a test account. Run `pnpm verify` before deploying.
4. Review `origin/archive/runner-auth-recovery` and `origin/archive/runner-resilience-harness` for earlier experiments. Compare each with `main` before reusing changes. Check the database migration history before applying any migration.

## Overview

My Workout Pal is an equipment-aware, installable workout planner and tracker. Guests can try a disposable practice set or inspect the five-day example. Members build routines, log interruption-safe workouts, and review actual sets, reps, and progress through Today, Routine, and Progress.

## Documentation

Start with `docs/wiki/index.md`. The project keeps Markdown as the canonical source and generates a same-content HTML counterpart for each maintained document.

## Privacy

The original narrated reference recording and every derived transcript, audio file, frame, and scratch report are private inputs. They are not part of this repository.
