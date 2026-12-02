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
| `[YOUR-LINKEDIN-ID]` (2 places) | Contact > LinkedIn button, and the printed resume header | the part after `linkedin.com/in/` in your profile URL, e.g. `ariff-abc123` |
| `[YEAR]` | Experience > Research paper | `2023` |
| `[PROJECT TITLE]` | Projects > PROJECT 05 (SHJ Interia) | `Production dashboard` |
| `[ADD WHAT YOU BUILT AND THE RESULT]` | PROJECT 05 description | one or two sentences |
| `[RESULT OR FEATURE 1]` … `3` | PROJECT 05 details pop-up | short bullet points |
| `[ADD YOUR STACK]` | PROJECT 04 and PROJECT 05 | `Node-RED · PostgreSQL · ThingsBoard` |
| `[EDIT THIS]` and `[ADD]` | Skills > Next up | e.g. `AWS`, `Docker`, `Terraform` |
| `[ADD LINK OR SCREENSHOT]` | bottom of every project pop-up | a link, or delete the line |
| `[YOUR-WEB3FORMS-ACCESS-KEY]` | Contact form | your Web3Forms key, see "Contact form" below |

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

## Deploy (GitHub Pages)

- Repo: <https://github.com/Arave69/Portfolio>
- Live site: <https://arave69.github.io/Portfolio/> (the `/Portfolio/` part is case-sensitive)
- Workflow: `.github/workflows/pages.yml` publishes the repo on every push to `main`.

One-time setup:

1. Open <https://github.com/Arave69/Portfolio/settings/pages>.
2. Under **Build and deployment > Source**, choose **GitHub Actions**. Nothing else needs to change.
3. Open the **Actions** tab. If the first "Deploy to GitHub Pages" run failed because Pages was not enabled yet, open it and click **Re-run all jobs**.
4. When the run is green, the site is live at the URL above. Later pushes deploy automatically in about a minute.

## Resume PDF

`resume.pdf` is the "Download resume" file. It is printed from the website itself: the print stylesheet at the end of the `<style>` block turns the page into a one-page A4 resume (press `Ctrl+P` on the site to see it).

Two ways to update it:

- **Use your own PDF:** save it as `resume.pdf` in the project folder, replacing the old one, then commit and push.
- **Regenerate from the site** after you fill in your details: start the local server (step 5 above), then in a second terminal run

  ```powershell
  & "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --disable-gpu --no-pdf-header-footer --virtual-time-budget=8000 --print-to-pdf="$PWD\resume.pdf" http://127.0.0.1:5510/
  ```

  Open `resume.pdf` and check it is still one page.

## Contact form (Web3Forms, free plan)

The form sends messages to your inbox through [Web3Forms](https://web3forms.com). The free plan allows 250 submissions per month with no credit card and no pay-as-you-go billing.

1. Open <https://web3forms.com>, type the email address that should receive messages, and click **Create Access Key**.
2. Open the email from Web3Forms and copy the access key (it looks like `a1b2c3d4-....`).
3. In `index.html` search for `[YOUR-WEB3FORMS-ACCESS-KEY]` and replace it with the key. Keep the quotes around it.
4. Commit and push (step 6 above). Send yourself a test message from the live site.

Notes:

- The access key is meant to be public. It only lets people send messages to you; it cannot read anything.
- Until the key is filled in, or if Web3Forms is unreachable, the form opens the visitor's email app with the message already written, so nothing is lost.
- The hidden `botcheck` box is a spam trap. Leave it in.

## Cloud hosting on AWS (S3 + CloudFront, HTTPS)

The same site also runs on AWS, defined as code in `infra/main.tf` (Terraform):

```
Browser --HTTPS--> CloudFront (edge cache, gzip/brotli, security headers)
                       |
                       | Origin Access Control (SigV4)
                       v
                   S3 bucket (private, all public access blocked)
```

What it shows:

- **Private origin.** The bucket blocks all public access. Its policy allows `s3:GetObject` only from this one CloudFront distribution (`AWS:SourceArn` condition).
- **HTTPS everywhere.** Requests over HTTP redirect to HTTPS, served on the free `*.cloudfront.net` certificate. HTTP/2 and HTTP/3 are on.
- **Edge caching and compression** through the AWS managed `CachingOptimized` policy.
- **Security headers** (HSTS, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`) through the managed `SecurityHeadersPolicy`.
- **Infrastructure as code.** `terraform destroy` removes everything.

### What you need

- An AWS account. A small static site like this usually stays inside the CloudFront free allowance. Check current pricing on the AWS site before you deploy, and set a billing alarm.
- [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), signed in with `aws configure sso` or `aws configure`. Use an IAM identity that can manage S3 and CloudFront, not the root account.
- [Terraform](https://developer.hashicorp.com/terraform/install) 1.6 or newer.

### Deploy

Run these from the repo root, one at a time:

```powershell
terraform -chdir=infra init
```

```powershell
terraform -chdir=infra apply
```

Type `yes` when asked. The CloudFront distribution takes a few minutes to deploy.

```powershell
$bucket = terraform -chdir=infra output -raw bucket_name
$dist = terraform -chdir=infra output -raw distribution_id
aws s3 sync . "s3://$bucket" --delete --exclude ".git/*" --exclude ".github/*" --exclude "infra/*" --exclude "tools/*" --exclude "README.md" --exclude ".gitignore"
aws cloudfront create-invalidation --distribution-id $dist --paths "/*"
terraform -chdir=infra output -raw site_url
```

Open the printed `https://....cloudfront.net` address.

### Update after a change

Run the `aws s3 sync` and `aws cloudfront create-invalidation` lines again. The invalidation clears the edge cache so visitors get the new version.

### Remove everything

```powershell
terraform -chdir=infra destroy
```

Notes:

- The `canonical` and `og:url` tags still point at the GitHub Pages address, so search engines treat that one as the main copy.
- For a custom domain, add an ACM certificate in `us-east-1` and set `aliases` and `viewer_certificate.acm_certificate_arn` on the distribution.
- Terraform state is git-ignored. Keep it local, or move it to an S3 backend later.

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
