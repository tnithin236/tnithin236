# GitHub Profile Setup Guide (delete this file after setup if you like)

## 1. Create the special repository
1. On GitHub click **+ > New repository**.
2. Name it **exactly `tnithin236`** (same as your username). Set it to **Public**.
3. Tick "Add a README" (you will overwrite it), then **Create repository**.
GitHub shows this repo's README on your profile page.

## 2. Upload the files
Copy everything from this folder into that repository, keeping this structure:
```
tnithin236/
├── README.md
├── assets/            (banner.svg, h-*.svg, p-*.svg)
└── .github/workflows/snake.yml
```
Using Git:
```powershell
git clone https://github.com/tnithin236/tnithin236.git
# copy the files in, then:
cd tnithin236
git add .
git commit -m "New profile README"
git push
```
Tip: the `.github` folder is hidden in File Explorer. Turn on View > Show > Hidden items.

## 3. Replace the portfolio placeholder
Open README.md in VS Code, press **Ctrl + H**, replace `PORTFOLIO_URL` with your live site address (for example your Vercel URL, including `https://`), and click Replace All.

## 4. Turn on the contribution snake
1. Repo **Settings > Actions > General > Workflow permissions**: choose **Read and write permissions**, Save.
2. Open the **Actions** tab, choose **Generate contribution snake**, click **Run workflow**.
3. After it finishes (about 1 minute) an `output` branch appears and the snake shows in the README. It then refreshes daily.
Until it runs once, the snake image is blank. That is normal.

## 5. How to change things later
| To change | Edit |
|---|---|
| Name, title, tagline | `assets/banner.svg` (search for the text and edit it) |
| About text | The paragraph under "About Me" in README.md |
| Skills | The badge rows in the Tech Stack table. Only add what you really use |
| A project | The `<a href>` link in README.md, and the title/description/tags in its `assets/p-*.svg` |
| Colours | The hex codes near the top of each SVG (`#8B5CF6` violet, `#22D3EE` cyan, `#D946EF` magenta) |
| Contact links | The badge links in README.md (top and bottom) |

## 6. Items to confirm (marked honestly, nothing invented)
- [ ] `PORTFOLIO_URL` replaced with your real site.
- [ ] **AI Spam Email Detection** card: the description and tags are generic because I could not read that repo. Edit `assets/p-spam.svg` to match your README.
- [ ] No profile photo is used. The banner has an "N" monogram. To use a photo, tell me and I will add it.
- [ ] Achievements list only what is on your portfolio. Add others (for example a project-expo prize) only if they are real.
- [ ] Stats cards use public services (github-readme-stats, streak-stats). They can be slow or rate-limited. If one stays blank, you can self-host it, or delete that line.

## 7. Validation checklist
- [ ] Open github.com/tnithin236 in a private window: banner, headings and 6 cards all load.
- [ ] Click each project card: every link opens the right repository.
- [ ] Portfolio, LinkedIn and Email buttons work.
- [ ] Stats cards show your username and live numbers (no sample values).
- [ ] Snake shows after the workflow has run once.
- [ ] Looks readable in both GitHub dark and light themes.
