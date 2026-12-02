# Ariff — portfolio

Personal portfolio of Ariff, system engineer at IRnow Sdn Bhd (industrial IoT: ThingsBoard CE, Node-RED, MQTT, Advantech WISE-4000, Siemens S7-200 SMART / IOT2050, PostgreSQL).

Plain HTML, CSS and JavaScript. No build step, no dependencies. Everything lives in `index.html` plus the `img/` folder.

## Fill in your details (step by step)

Every value still missing is written in square brackets in UPPER CASE, for example `[YOUR DEGREE, UNIVERSITY, YEAR]`. You replace the whole thing, brackets included.

### 1. Get the code on your PC

```powershell
git clone https://github.com/Arave69/Portfolio.git
cd Portfolio
code .
```

(`code .` opens the folder in VS Code. Any text editor works.)

### 2. Find every placeholder

1. In VS Code press `Ctrl+Shift+F` (search in all files).
2. Click the `.*` button in the search box to turn on regular expressions.
3. Search for `\[[A-Z]` . Every hit is a placeholder.

### 3. Replace each placeholder

All of these are in `index.html`.

| Search for | Where it shows | Replace with (example) |
|---|---|---|
| `[YOUR DEGREE, UNIVERSITY, YEAR]` | About > Personal details | `BSc Computer Science, Universiti X, 2024` |
| `[YOUR-LINKEDIN-ID]` | Contact > LinkedIn button | the part after `linkedin.com/in/` in your profile URL, e.g. `ariff-abc123` |
| `[YEAR]` | Experience > Research paper | `2023` |
| `[PROJECT TITLE]` | Projects > PROJECT 05 (SHJ Interia) | `Production dashboard` |
| `[ADD WHAT YOU BUILT AND THE RESULT]` | PROJECT 05 description | one or two sentences |
| `[RESULT OR FEATURE 1]` … `3` | PROJECT 05 details pop-up | short bullet points |
| `[ADD YOUR STACK]` | PROJECT 04 and PROJECT 05 | `Node-RED · PostgreSQL · ThingsBoard` |
| `[EDIT THIS]` and `[ADD]` | Skills > Next up | e.g. `AWS`, `Docker`, `Terraform` |
| `[ADD LINK OR SCREENSHOT]` | bottom of every project pop-up | a link, or delete the line |

Tips:

- The project texts are in the `projects = [ ... ]` list inside the `<script>` near the bottom of `index.html`. Keep the quotes `'...'` around each text. If your text contains an apostrophe, write it as `\'` (example: `'Ariff\'s dashboard'`).
- To add another skill, add a name to an `items:[...]` list in `cats = [ ... ]`, for example `items:['Cloud engineering','AWS','Docker']`.
- To add a list item, separate entries with a comma: `list:['First','Second']`.

### 4. Replace the placeholder pictures

The pictures in `img/` are drawings with "placeholder" written on them.

| File | Shown in | Best size |
|---|---|---|
| `img/profile.svg` | About photo | 400 × 480 (portrait) |
| `img/project-mdec.svg` | PROJECT 01 | 800 × 500 |
| `img/project-wisedata.svg` | PROJECT 02 | 800 × 500 |
| `img/project-oee.svg` | PROJECT 03 | 800 × 500 |
| `img/project-inventory.svg` | PROJECT 04 | 800 × 500 |
| `img/project-client.svg` | PROJECT 05 | 800 × 500 |

If your picture is a `.jpg` or `.png`, put it in `img/` and change the file name in `index.html` (search for the old name, e.g. `project-mdec.svg`). Keep pictures under about 300 KB so the page stays fast. Blur any client names or data you are not allowed to show.

### 5. Check it on your PC

```powershell
python -m http.server 5510
```

Open <http://localhost:5510> in your browser. Press `Ctrl+C` in the terminal to stop.

### 6. Publish

```powershell
git add -A
git commit -m "Fill in education and LinkedIn"
git push
```

GitHub Actions deploys the site about one minute after the push.

## Sharing preview (SEO and social)

- Title, description, Open Graph and Twitter tags are at the top of `index.html`. They point at `https://arave69.github.io/Portfolio/`. If the site moves (custom domain, CloudFront), search for `arave69.github.io/Portfolio` and replace it.
- `favicon.svg` is the browser tab icon.
- `og-image.png` (1200 × 630) is the picture shown when the link is shared on LinkedIn, WhatsApp, X and others. Its source is `tools/og-image.html`.

### Regenerate og-image.png

Start the local server (step 5 above), then in a second terminal:

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --disable-gpu --hide-scrollbars --window-size=1200,630 --virtual-time-budget=8000 --screenshot="$PWD\og-image.png" http://127.0.0.1:5510/tools/og-image.html
```

LinkedIn caches previews. After changing the image, paste your URL into <https://www.linkedin.com/post-inspector/> to refresh it.
