# dorktool

A small static web app to generate Google dorks for authorized reconnaissance.

**Live demo:** https://0xincainsider.github.io/dorktool/

---

## What it does

`dorktool` groups Google dorks by category so you can copy a query and adapt it to your target:

- Google Dorks
- Recon and subdomains
- Archives and history
- OSINT and intelligence
- Specific file types

It runs entirely in the browser. No backend, no tracking, no data collection.

## Usage

Open the live demo or run it locally:

```bash
git clone https://github.com/0xincainsider/dorktool.git
cd dorktool
# open index.html in your browser
```

Or serve it with any static server:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Structure

```text
dorktool/
├── index.html   # UI and styles
└── script.js    # dork catalog and interactions
```

## Disclaimer

Use only against assets you own or have explicit authorization to test. Google dorking can violate terms of service and local law if used without permission.

## License

MIT
