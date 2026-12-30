# WhatIf Render Worker — 40-Runner Dual-Repo Setup (FREE, PC-Off, 0% Quality Loss)

## Ye Kya Karta Hai:
- **Repo 1 (`whatif-studio-cloud`):** Main controller — episode uthata hai, `20` chunks render karta hai, sab stitch karke YouTube **`UNLISTED`** + Drive **`ready/`** upload karta hai.
- **Repo 2 (`whatif-render-worker`):** Extra `20` free parallel cloud computers! Same time par **20 aur chunks** render karke apne public release (`w-ckpt-<episode_id>`) mein save karta hai.
- **Total Speed:** `20 + 20 = 40` parallel runners → **`~5 ghante` → `~2.5 ghante`** (₹0 cost, **100% same `#1 what-if-ultimate-studio` quality!**).
- **Zero Extra Upload Secrets:** Worker repo apna built-in `GITHUB_TOKEN` use karta hai.

## Exact Setup (Sirf 2 Minute Ka Kaam — `ep05` Complete Hone Ke Baad):
1. GitHub par ek naya **public blank repo** banao:
   - Name: `whatif-render-worker`
   - Owner: `ashrafnadim47-creator`
2. Is folder (`C:\Users\WINDOWS\.gemini\antigravity\scratch\whatif-render-worker`) ko us repo par push kar do (`main` branch).
3. GitHub Settings → Developer settings → **Fine-grained token** (sirf `whatif-render-worker` repo, `Contents: Read` + `Actions: Write` ya classic `repo` scope) banakar `whatif-studio-cloud` ke Secrets mein **`WORKER_DISPATCH_TOKEN`** naam se add kar do.
4. `whatif-studio-cloud/.github/workflows/render_ultimate.yml` ko update karke:
   - Wave `0`: Repo 1 renders `00–19` **AND** simultaneously dispatches Repo 2 to render `20–39` (**40 runners ek saath!**)
   - Next wave: Repo 1 renders `40–59` (`+` any missing chunks)
   - `finalize`: Dono public releases (`ckpt-<ep>` aur `w-ckpt-<ep>`) se saare `60/60` chunks download → stitch + `-14 LUFS` mux → YouTube **`UNLISTED`** → Drive **`ready/`** compressed → dono temp releases clean!

## Roz Ka Automatic Timeline (40 Runners + PC 100% Band):
- **5:30 AM IST:** `whatif-studio-cloud` naya episode uthata hai (ya Apps Script har 15 min mein trigger karta hai).
- **5:30 – 7:10 AM IST:** **40 parallel runners** (`Repo 1: 00–19` + `Repo 2: 20–39`)!
- **7:10 – 8:50 AM IST:** **Wave 2 (`40–59`)** finish + `finalize` (YouTube **`UNLISTED`** + Drive **`ready/`**)!
- **8:30 PM IST:** `publish_public.yml` roz 1 oldest `UNLISTED` video ko khud **`PUBLIC`** kar deta hai!
