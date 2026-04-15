# Madisons' Performance Nutrition Tool

Internal coach-facing nutrition calculator for Madisons' coaches. Calculates calorie targets, macro splits, meal distribution, and PN hand portion equivalents for individual clients.

## What it does

- Per-coach login with separate client lists, plus guest access
- Full client intake form with skippable optional fields (skipping BF% does not affect other fields)
- Harris-Benedict BMR + activity multiplier → TDEE
- Goal-based calorie adjustment (deficit/surplus) with dropdown band + fine-tune slider
- Macro split: protein anchor slider (1.6–3.0g/kg), fat % slider, carbs from remainder
- Meal distribution: even split or custom % weighting per meal
- Carb timing: distribute carbs around training window (pre/post loading)
- PN hand portion totals — daily and per meal
- Coach notes: flags aggressive deficits, surplus risk, recomp expectations, LBM protein consideration
- Print / save as PDF output (browser print dialog)

## Setup

No build step. No dependencies. Pure HTML, CSS, and vanilla JavaScript.

**To run locally:**

```bash
# Option 1 — open directly in browser
open index.html

# Option 2 — serve with any static server
npx serve .
# or
python3 -m http.server 8080
```

**To deploy:**

Works on any static host. Recommended options:

- **GitHub Pages** — push to a repo, enable Pages under Settings → Pages → Deploy from branch (`main`, `/root`)
- **Netlify** — drag the folder into [app.netlify.com/drop](https://app.netlify.com/drop)
- **Vercel** — `npx vercel` in the project directory

## GitHub setup (first time)

```bash
cd madisons-nutrition-tool
git init
git add .
git commit -m "Initial commit"

# Create a new empty repo on GitHub, then:
git remote add origin https://github.com/YOUR_USERNAME/madisons-nutrition-tool.git
git branch -M main
git push -u origin main
```

**Pushing updates:**

```bash
git add .
git commit -m "Describe what changed"
git push
```

## Data storage

All data is stored in `localStorage` in the user's browser under the key `mn_v2`. There is no backend or database.

- Data is tied to the specific browser and device
- Clearing browser storage will erase all coaches and clients
- Each coach's data is stored under their username key
- Guest data is stored under a reserved `__guest__` key and persists in localStorage across sessions on the same browser

## Guest mode

Any user can access the tool as a guest without creating an account. Guest clients are stored in localStorage the same as any coach's clients. Multiple people sharing a browser will share the same guest session — for separate data, each person should create an account.

## Multi-device note

Because storage is browser-local, each coach's data lives on their own machine. If coaches need cross-device access, a lightweight backend (Node/Express + SQLite, or Supabase free tier) would be the next step.

## File structure

```
madisons-nutrition-tool/
├── index.html      # Entire application — single file
├── README.md
└── .gitignore
```

## Calculation methodology

**BMR — Harris-Benedict (revised)**
- Male: `88.362 + (13.397 × kg) + (4.799 × cm) − (5.677 × age)`
- Female: `447.593 + (9.247 × kg) + (3.098 × cm) − (4.330 × age)`

**TDEE multipliers**

| Activity level | Multiplier |
|---|---|
| Sedentary | 1.2 |
| Lightly active | 1.375 |
| Moderately active | 1.55 |
| Very active | 1.725 |
| Extremely active | 1.9 |

**Calorie adjustment**
- Fat loss: 10–35% deficit (coach-controlled)
- Muscle gain / performance: 3–15% surplus (coach-controlled)
- Recomposition / maintenance: TDEE

**Macros**
- Protein: Xg/kg bodyweight (slider, default 2.0g/kg)
- Fat: % of total calories (slider, default 27.5%)
- Carbs: remainder

**PN hand portions**
- 1 palm ≈ 22.5g protein
- 1 cupped hand ≈ 22.5g carbs
- 1 thumb ≈ 8.5g fat
- Minimum 5 fist portions of vegetables daily

## License

Internal use only — Madisons'.
