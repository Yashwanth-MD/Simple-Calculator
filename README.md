# Simple Calculator

A tiny, responsive calculator built with **HTML**, **CSS**, and **JavaScript** — great as a mini project for practice and as a portfolio piece.

---

## Table of Contents

1. About

2. Features

3. Demo / Screenshot

4. Files & Project Structure

5. How it works (code overview)

6. Run locally (quick)

7. Step-by-step: Push this project to GitHub using VS Code (A → Z)

   * Method A — Using HTTPS (recommended for beginners)

   * Method B — Using SSH (recommended if you already set up SSH keys)

   * Using VS Code Source Control UI (no terminal)

   * Optional: Deploy with GitHub Pages

8. Recommended .gitignore

9. Security note / Known issues

10. Possible improvements & next steps

11. License

12. Contact / Credits

## About

This is a simple calculator web app made with basic front-end technologies. It demonstrates DOM manipulation, simple event handling, and basic styling. Ideal for beginners learning how to structure a small project and push it to GitHub.

## Features

* Basic arithmetic: `+`, `-`, `*`, `/`
* Decimal support
* Clear (`C`) button
* Responsive-ish layout (table-based layout in the example)
* Code split into `index.html`, `style.css`, `index.js`

## Demo / Screenshot

> Add a screenshot or GIF here. Example:

```
![screenshot](simple-calculator.png)
```

## Files & Project Structure

```
simple-calculator/
├─ index.html
├─ style.css
├─ index.js
├─ README.md         <-- this file
├─ .gitignore
└─ screenshot.png    <-- optional
```

## How it works (code overview)

**index.html**

* A table-based layout contains buttons (`input[type=button]`) and an input (`id="result"`) showing the expression and result.
* Each button calls a JS function via inline `onclick` handlers: `display('1')`, `clearScreen()`, `calculate()`.

**style.css**

* Provides layout, sizing, and colors. `.calculator` holds the container; `.display-box` styles the display. Buttons have rounded corners and active styles.

**index.js**

* `function display(value)` appends `value` to the display input.
* `function clearScreen()` clears the display.
* `function calculate()` reads the expression and uses `eval()` to compute the result, then writes it back to the display.

**Important note:** `eval()` is used for simplicity but can be unsafe for untrusted input. For a production-ready calculator, replace `eval()` with a safe expression parser or implement a simple expression evaluator.

## Run locally (quick)

1. Clone or copy the project folder.
2. Open `index.html` in your browser (double-click or `right-click → Open With → Browser`).

**Using Live Server in VS Code (recommended)**

* Install the *Live Server* extension in VS Code.
* Right-click on `index.html` and select **Open with Live Server**. The browser will auto-reload as you edit files.

## Step-by-step: Push this project to GitHub using VS Code (A → Z)

> The README includes both terminal commands and GUI steps so you can use whichever you prefer.

### Prerequisites

* Visual Studio Code installed.
* Git installed and available in terminal (or use VS Code built-in Git).
* A GitHub account.

### Method A — Using HTTPS (easy for beginners)

1. **Create a repository on GitHub**

   * Go to GitHub → click **New** repository.
   * Name it (e.g. `simple-calculator`), add a description, choose Public or Private, and **do not** initialize with a README if you already have one locally (to avoid merge conflicts). Click **Create repository**.

2. **Open your project folder in VS Code**

   * `File → Open Folder...` and select the `simple-calculator` folder.

3. **Initialize git locally (if not already)**

   * Open Terminal in VS Code (\`Ctrl+\`\`) and run:

```bash
git init
```

4. **Add files and commit**

```bash
git add .
git commit -m "Initial commit: add simple calculator project"
```

5. **Set the branch name to `main` (optional but recommended)**

```bash
git branch -M main
```

6. **Add remote origin**

* On GitHub's new repo page you'll see instructions — copy the HTTPS URL, then run:

```bash
git remote add origin https://github.com/Yashwanth-MD/Simple-Calculator.git
```

7. **Push to GitHub**

```bash
git push -u origin main
```

* On first push GitHub will prompt for credentials. GitHub removed password authentication for HTTPS: use a **Personal Access Token (PAT)** as password, or configure SSH (Method B). If you're using the GitHub Desktop or VS Code credential helpers, follow their prompts.

### Method B — Using SSH (if you have SSH keys configured)

1. If you don't have an SSH key already, generate one (Linux/macOS/Windows with Git Bash):

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
# or for older systems: ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

2. Copy the public key (`~/.ssh/id_ed25519.pub`) and add it to your GitHub account (Settings → SSH and GPG keys → New SSH key).

3. On GitHub create a new repo (as in Method A). Copy the SSH clone URL (something like `git@github.com:username/simple-calculator.git`).

4. In your VS Code terminal:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin git@github.com:USERNAME/REPO_NAME.git
git push -u origin main
```

This will use SSH authentication and won’t require entering a PAT each time.

### Using VS Code Source Control UI (no terminal)

1. Open the folder in VS Code.
2. Click the **Source Control** icon on the left (or press `Ctrl+Shift+G`).
3. Click **Initialize Repository**.
4. Stage changes by clicking the `+` icons next to files or **+** next to Changes.
5. Write a commit message (e.g. `Initial commit`) and click the check mark to commit.
6. Click the “•••” menu → **Publish Branch** (VS Code may ask you to sign in to GitHub) — follow prompts to publish to GitHub. VS Code will create the remote for you and do the push.

### Optional: Deploy with GitHub Pages

1. Push your repo to GitHub (main branch).
2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment** choose **Deploy from a branch**, select branch `main` and folder `/ (root)`.
4. Click **Save**. After a minute your site will be available at `https://<USERNAME>.github.io/<REPO_NAME>/`.

## Recommended `.gitignore`

```
# macOS
.DS_Store

# VS Code
.vscode/

# logs
*.log

# node modules (not used here but common)
node_modules/

# npm debug
npm-debug.log*
```

## Security note / Known issues

* **Using `eval()`**: The current `calculate()` uses `eval()` to evaluate expressions. `eval()` is unsafe for untrusted input and can execute arbitrary code. For a beginner project this is OK, but for production replace `eval()` with a safe parser (e.g., write a simple shunting-yard parser or use a library).
* The UI uses inline `onclick` handlers. Consider separating JavaScript event bindings from HTML for cleaner code.

## Possible improvements & next steps

* Implement keyboard input (listen for `keydown` events).
* Add parentheses `(` and `)` support and operator precedence—avoid `eval()` for this.
* Add backspace key and long-press behavior for mobile.
* Improve accessibility (ARIA roles, better focus styles, larger tap targets for mobile).
* Add unit tests for the evaluation logic (if you replace `eval()` with your own parser).
* Make the design fully responsive (flexbox/grid, not table layout).

## License

This project is open-source — choose a license (e.g., **MIT**). Example short MIT header:

```
MIT License

Copyright (c) YEAR YOUR_NAME

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions: ...
```

## Contact / Credits

Made by **(Yashwanth-MD)** — add your GitHub profile or email.

If you want, I can:

* Create a `.gitignore` file for you,
* Convert inline JS to a separate event-listener implementation,
* Replace `eval()` with a safe evaluator,
* Prepare the exact Git commands you need for your username and repo (just paste your repo URL) — I will then give you the final command block ready to copy.

---

**Happy coding!** 🎉
