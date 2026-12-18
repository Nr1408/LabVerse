# LabVerse

LabVerse is an educational virtual-lab project for exploring physics and chemistry experiments through browser-based pages, simulations, and supporting theory.

## Experiments

- **Planck's constant** — experiment theory and background (`theory1.html`)
- **Semiconductor diode** — forward- and reverse-bias V-I characteristics (`theory2.html`)
- **Abel's flash point apparatus** — experiment theory and procedure (`theory3.html`, `theory4.html`)

The repository also includes a login and registration interface (`login.html`) and JavaScript and CSS assets for the project.

## Run locally

You need [Node.js](https://nodejs.org/) and npm.

```bash
git clone https://github.com/Nr1408/LabVerse.git
cd LabVerse
npm install
npm start
```

Open <http://localhost:5000/login.html> in your browser. The Express server serves the project files and listens on port `5000` by default; set the `PORT` environment variable to use a different port.

## Project files

- `login.html`, `scriptlog.js`, `style.css` — sign-in and registration interface
- `theory1.html`–`theory4.html` — experiment theory pages
- `script*.js`, `styles*.css` — experiment scripts and styles
- `server.js` — Express server and authentication endpoints

## Development note

This project is intended for learning and demonstration. The current backend stores account records in `users.json`; do not use real passwords or deploy it as-is.