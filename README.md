# Portfolio

## Setup

1. Install VS Code, Git, and Node.js.
2. Verify the installations:

```bash
git --version
node --version
npm --version
```

3. Open this project in VS Code.
4. Use the Live Server extension to run `index.html`.

## Project Structure

```text
portfolio-site/
├── index.html
├── about.html
├── contact.html
├── styles/
│   └── main.css
├── images/
└── README.md
```

## Design

The site uses semantic HTML5, CSS Flexbox/Grid, responsive media queries, a mobile hamburger menu, and hover effects on links and buttons.

## Deployment

Push the project to a GitHub repository:

```bash
git init
git add .
git commit -m "Initial portfolio"
git remote add origin https://github.com/username/repo-name.git
git push -u origin main
```

Then go to **Settings → Pages**, set the branch to `main` and the folder to `/(root)`.
