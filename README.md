# frouks.github.io

Persönliche Website, gehostet über GitHub Pages.

- Live: https://frouks.github.io
- Inhalt bearbeiten: `index.html` (Texte) und `style.css` (Design)

## Eigene Domain
1. Domain kaufen (z. B. bei INWX, Namecheap, Cloudflare, Strato …).
2. Beim Domain-Anbieter DNS-Einträge setzen:
   - Apex-Domain (`example.de`): vier `A`-Records auf
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www`: `CNAME` auf `frouks.github.io`
3. Im Repo unter **Settings → Pages → Custom domain** die Domain eintragen
   (legt automatisch eine `CNAME`-Datei an) und danach **Enforce HTTPS** aktivieren.
