# QiVoice — Tailwind CSS demo

This workspace contains a minimal `index.html` that uses the Tailwind CSS CDN for quick prototyping.

Files added:

- `index.html` — example landing page built with Tailwind utilities.

How to use

- Open `index.html` in your browser (double-click or `Start-Process` in PowerShell):

```powershell
Start-Process .\index.html
```

Switching to a build setup (optional)

If you want Tailwind's full build pipeline (recommended for production), run these commands in PowerShell:

```powershell
npm init -y ; npm install -D tailwindcss postcss autoprefixer ; npx tailwindcss init -p
```

Then create a source CSS file and update `tailwind.config.js` and your build scripts. See https://tailwindcss.com/docs/installation for details.
