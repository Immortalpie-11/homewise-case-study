# Homewise

An AI interior planning tool for Indian homeowners. Share your room, budget and style, and get a realistic design with materials and itemised costs in minutes.

**[Try it](https://www.homewiseapp.in/)** · **[Design case study](https://sivaguruportfolio.framer.website/work/homewise/)**

This page explains how I designed and built Homewise. The source code is private.

![Homewise home page](images/homepage.jpg)

| Before | After |
| --- | --- |
| ![Empty living room](images/living-room-before.jpg) | ![The living room designed by Homewise](images/living-room-after.jpg) |

## The problem

Homeowners often have to pay a designer before they know whether an idea fits their room or budget. Most online tools don't reflect Indian room layouts, materials or local prices.

## What it does

1. **Upload:** add room photos and rough dimensions
2. **Preferences:** choose materials, furniture, storage and a budget tier
3. **Design and revise:** get a realistic render, a material spec and an itemised cost estimate adjusted by city, then ask for changes

## What I changed after testing

Product analytics and usability testing showed two places where people got stuck:

- **Exact budget fields were too demanding.** I replaced them with budget bands and saved progress between sessions.
- **Style names were too abstract.** I replaced them with moodboards showing real finishes, lighting and textures.

In controlled testing, drop-off then stayed under 3% per step.

## How it's built

- **App:** Next.js, TypeScript and Tailwind CSS
- **Database, sign-in and file storage:** Supabase
- **Design generation:** OpenAI image models and Anthropic's Claude
- **Development:** AI-assisted, with Claude Code and Cursor

## How Homewise uses Supabase

- **Auth:** people sign in with Google or an email magic link, so there is no password to remember
- **Database and Storage:** projects and room photos are kept between visits
- **Row-Level Security:** keeps each person's data separate

## My role

I did the research, design, build and launch on my own.
