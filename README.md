# Polymer: Laundry Care

A web app that reads the care tag on your clothes and explains, in plain language, how to wash, dry and iron them.

**[Live demo](https://laundry-care-pearl.vercel.app)** (you need an account to scan)

## How it works

1. Photograph the garment, then its care tag.
2. Gemini identifies the ISO 3758 care symbols, plus the garment's colour and pattern.
3. Fixed rules in the code turn those into care instructions.
4. Save the scan to your account to look it up later.

**The AI never writes the advice.** Gemini can only choose from a fixed list of 19 symbols and 16 colours, and the server discards any symbol that isn't on the list. Every instruction comes from the rules in `shared/`, so the AI can misread a tag but it can't make up washing advice.

## Features

- Plain-language instructions for washing, bleaching, drying, ironing and professional care
- Advice based on colour, such as what to wash it with and whether to turn it inside out
- A warning when a symbol was hard to read
- Manual symbol selection to correct a scan
- Accounts with a private gallery of saved scans

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | React 19, TypeScript, bundled with Bun |
| Backend | Bun's built-in HTTP server, TypeScript |
| AI | Gemini API with structured JSON output |
| Accounts, database and photos | Supabase |
| Tests | Bun's test runner |

If one Gemini model is busy, rate-limited or unavailable, the server tries the next one in its list.

## Run it locally

You need [Bun](https://bun.com), a Gemini API key and a Supabase project.

1. Clone the project and install its packages:

   ```bash
   git clone https://github.com/Dark-Knight17/laundry_care.git
   cd laundry_care
   bun install
   ```

2. Copy `.env.example` to `.env` and fill it in:

   | Variable | Value |
   | --- | --- |
   | `GEMINI_API_KEY` | Your Gemini API key |
   | `SUPABASE_URL`, `BUN_PUBLIC_SUPABASE_URL` | Your Supabase project URL |
   | `SUPABASE_PUBLISHABLE_KEY`, `BUN_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Your Supabase publishable key |
   | `SUPABASE_SECRET_KEY` | Your Supabase secret key, used only by the server |
   | `PUBLIC_API_URL`, `BUN_PUBLIC_API_URL` | `http://localhost:3000` |

   Never put the secret key in a variable that starts with `BUN_PUBLIC_`, because those are included in the browser code.

3. In Supabase, create a private storage bucket named `garment_photos` and a table named `scans` with these columns: `id`, `user_id`, `garment_photo_url`, `detected_symbols`, `instructions`, `colour_id`, `colour_pattern`, `colour_confidence` and `created_at`.

4. Start the backend, then the frontend in a second terminal:

   ```bash
   bun backend/server.ts
   ```

   ```bash
   bun run dev:frontend
   ```

   The API runs on port 3000. Open the address that the frontend prints, usually http://localhost:3001.

## Tests

With `.env` filled in, run:

```bash
bun test
bun run typecheck
```

The tests cover the care rules, symbol and colour parsing, navigation, error messages and key screens.

## Project structure

```
backend/   API routes, sign-in checks, and the Gemini and Supabase clients
frontend/  React app
shared/    Care symbols, colours and the rules that produce the advice
brand/     Logo and app icons
scripts/   Icon generation and build steps
```

## Author

Israel Pedro: [Portfolio](https://dark-knight17.github.io/portfolio/) | [GitHub](https://github.com/Dark-Knight17)
