# Lovro – Personal Website

A simple, fast personal website made of plain HTML, CSS and JavaScript.
No Node, no npm, no build step, no server. It works by double-clicking
`index.html`, and it deploys to Netlify as-is.

## What's in this folder

```
portfolio-site/
├── index.html     ← all your text lives here
├── styles.css     ← colors, fonts, layout
├── script.js      ← mobile menu, scroll animations (optional extras)
├── images/        ← your photos and project images
│   ├── profile.svg      (placeholder: your photo)
│   ├── project-1.svg    (placeholder: project images)
│   ├── project-2.svg
│   ├── project-3.svg
│   ├── og-image.png     (the preview image shown when your link is shared)
│   └── favicon.svg      (the little icon in the browser tab)
└── README.md      ← this guide
```

---

## 1. Open the site on your computer

1. Find the `portfolio-site` folder on your computer.
2. Double-click **`index.html`**.
3. It opens in your web browser. That's it.

After you edit a file and save it, go back to the browser and press
**Refresh** (`Ctrl + R` on Windows, `Cmd + R` on Mac) to see the change.

> Tip: to edit the files, use a free text editor such as
> [Visual Studio Code](https://code.visualstudio.com/). Avoid Word or
> Pages, because they add hidden formatting that breaks web files.

---

## 2. Put the project on GitHub

You only do this once. The easiest way for a beginner is GitHub's website.

### Option A: in the browser (no command line)

1. Sign in at [github.com](https://github.com).
2. Click the **+** in the top-right corner and choose **New repository**.
3. Give it a name, for example `personal-website`.
4. Choose **Public** (or Private; both work with Netlify).
5. Leave "Add a README file" **unticked** (you already have one).
6. Click **Create repository**.
7. On the next page, click the link **"uploading an existing file"**.
8. Open your `portfolio-site` folder, select **everything inside it**
   (`index.html`, `styles.css`, `script.js`, `README.md` and the
   `images` folder) and drag it onto the GitHub page.
   Drag the *contents* of the folder, not the folder itself, so that
   `index.html` sits at the top level of the repository.
9. Scroll down and click **Commit changes**.

To update the site later, open the repository on GitHub, click
**Add file → Upload files**, drag in the changed files, and commit.

### Option B: with Git on the command line

If you have [Git](https://git-scm.com/downloads) installed, first create
an empty repository on GitHub (steps 1–6 above), then open a terminal
in the `portfolio-site` folder and run:

```bash
git init
git add .
git commit -m "First version of my website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/personal-website.git
git push -u origin main
```

Replace `YOUR-USERNAME` and `personal-website` with your own.
For later updates:

```bash
git add .
git commit -m "Describe what you changed"
git push
```

---

## 3. Publish it on Netlify (automatic updates from GitHub)

1. Go to [app.netlify.com](https://app.netlify.com) and sign up or log in
   (choosing **Sign up with GitHub** is easiest).
2. Click **Add new project** and choose **Import an existing project**.
3. Choose **GitHub** and give Netlify permission when asked.
4. Pick your repository (for example `personal-website`).
5. On the settings screen:
   - **Branch to deploy:** `main`
   - **Build command:** leave it **empty**
   - **Publish directory:** leave it **empty** (this means the root of
     the repository, where `index.html` is)
6. Click **Deploy**.
7. After a few seconds you get a link like
   `https://something-random.netlify.app`. Your site is live.

From now on, **every time you push or upload changes to GitHub, Netlify
redeploys the site automatically**. You don't need to do anything else.

Optional: under **Project configuration → Change project name** you can
pick a nicer address, such as `lovro.netlify.app`. You can also connect
your own domain under **Domain management**.

### After your site is live: fix the sharing links

Open `index.html` and replace every `https://YOUR-SITE.netlify.app`
(there are 5, near the top in the `<head>`) with your real address.
This makes the preview image appear when you share your link on
LinkedIn, WhatsApp, Slack and so on.

---

## 4. Where to edit your text and images

### Your text

Everything is in **`index.html`**. Search the file (`Ctrl + F` /
`Cmd + F`) for **`EDIT ME`** to jump to each spot.

| What                      | Where in `index.html`                         |
|---------------------------|-----------------------------------------------|
| Browser tab title, Google & sharing description | the `<head>` at the very top |
| Name, tagline, intro      | the `HERO` section                            |
| Bio and skills            | the `ABOUT` section                           |
| Projects                  | the `PROJECTS` section (one `<li>` per card)  |
| Jobs and education        | the `EXPERIENCE & EDUCATION` section          |
| Email, LinkedIn, GitHub   | the `CONTACT` section                         |

**Placeholders are highlighted in yellow** on the page so you can spot
them. They look like `[Project name 1]` and have `class="placeholder"`
in the code. When you replace the text, also delete
`class="placeholder"` (or just the word `placeholder` from the class
list) so the yellow highlight disappears.

Examples:

```html
<!-- before -->
<p class="placeholder">[PLACEHOLDER: Your longer bio goes here...]</p>
<!-- after -->
<p>I'm an INSEAD MBA candidate who ...</p>
```

```html
<!-- a project link: put the real URL in href -->
<a href="https://example.com/my-project" class="card-link">My Project</a>
```

To **add a project**, copy one whole block from `<li class="reveal">`
to its closing `</li>` and paste it below. To **remove** one, delete its
block. The same works for experience entries.

### Your images

1. Put your image files into the **`images`** folder.
2. In `index.html`, change the `src="images/..."` to the new file name.
3. Update the `alt="..."` text to describe the image (this helps
   visitors using screen readers, and Google).

| Placeholder file          | Replace with                          | Ideal size        |
|---------------------------|---------------------------------------|-------------------|
| `images/profile.svg`      | your photo, e.g. `profile.jpg`        | square, 600×600 px or larger |
| `images/project-1.svg` …  | screenshots or images of each project | 1200×675 px (16:9) |
| `images/og-image.png`     | a sharing preview image (keep the same name to skip editing) | exactly 1200×630 px, PNG or JPG |
| `images/favicon.svg`      | your own tab icon (optional)          | square            |

Tips:
- File names: lowercase, no spaces (`my-photo.jpg`, not `My Photo.JPG`).
  Web addresses are case-sensitive on Netlify, so `Photo.jpg` and
  `photo.jpg` are different files there.
- Keep photos under about 300 KB so the site stays fast. A free tool
  like [Squoosh](https://squoosh.app) can shrink them.

### Colors and fonts

Open **`styles.css`**. The colors are at the very top in the `:root`
block (the dark-mode colors are just below). Change `--accent` to
change the main highlight color everywhere.

The site uses each visitor's built-in system font (San Francisco on
Apple devices, Segoe UI on Windows, Roboto on Android), so there are no
font files to download and it works offline. If you want a specific
font later, download its `.woff2` files into a `fonts` folder and ask
for help adding them.

---

## Good to know

- **Light / dark mode** follows the visitor's device setting automatically.
- **Animations** are turned off automatically for visitors who have
  "reduce motion" switched on in their device settings.
- **Keyboard friendly:** press `Tab` on the page to move through links;
  the first `Tab` offers "Skip to main content".
