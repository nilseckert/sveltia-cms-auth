# sveltia-cms-auth

Login per Klick („Mit GitHub anmelden“) für [Sveltia CMS](https://sveltiacms.app/), als
Cloudflare Worker. **Ein Worker für beliebig viele Websites.**

Der eigentliche Code kommt unverändert aus dem offiziellen Projekt
[sveltia/sveltia-cms-auth](https://github.com/sveltia/sveltia-cms-auth). Dieses Repo bindet es nur
als Abhängigkeit ein – festgelegt auf einen bestimmten Commit in `package.json` – und enthält die
Cloudflare-Konfiguration.

| Datei | Zweck |
| --- | --- |
| `package.json` | Abhängigkeit auf das Original, festgelegt auf einen Commit |
| `src/index.js` | Eine Zeile: übernimmt den Worker aus dem Original |
| `wrangler.toml` | Name und Einstellungen des Workers |

## Einrichtung (einmalig)

Ausführliche Anleitung im Original-README:
https://github.com/sveltia/sveltia-cms-auth#how-to-use-it

1. **Cloudflare:** Dieses Repo unter *Workers & Pages* als Worker `sveltia-cms-auth` verbinden
   (Build command leer, Deploy command `npx wrangler deploy`). Worker-Adresse notieren:
   `https://sveltia-cms-auth.<SUBDOMAIN>.workers.dev`
2. **GitHub App registrieren**
   ([Vorlage](https://github.com/settings/apps/new?name=Sveltia+CMS+Login&url=https://github.com/sveltia/sveltia-cms-auth&webhook_active=false&contents=write)):
   - Callback URL: `<Worker-Adresse>/callback`
   - Expire user authorization tokens: an; Webhook: aus
   - Repository permissions: *Contents* **Read and write**, sonst nichts
     (*Pull requests* nur, wenn ein CMS den Editorial Workflow nutzt)
   - Where can this GitHub App be installed: *Only on this account*
     (*Any account*, sobald ein Repo einer Organisation gehört)
   - Client ID notieren, ein Client Secret erzeugen
   - App installieren → *Only select repositories* → die Website-Repos auswählen
3. **Worker-Variablen** (Cloudflare → sveltia-cms-auth → Settings → Variables and Secrets):
   - `GITHUB_CLIENT_ID` – Client ID der App
   - `GITHUB_CLIENT_SECRET` – Client Secret, als **Secret**
   - `ALLOWED_DOMAINS` – alle Domains, deren CMS sich anmelden darf (siehe unten)

Client ID und Secret gehören nur in Cloudflare, nie in ein Repository.

## Eine Website anschließen

1. GitHub → Settings → Applications → *Installed GitHub Apps* → die App → *Configure* →
   das Repo der Website hinzufügen.
2. Die Domain(s) der Website an `ALLOWED_DOMAINS` anhängen, kommagetrennt, z. B.:
   ```
   www.sieben-zwerge-waldkindergarten.de, sieben-zwerge-waldkindergarten.de, *.<SUBDOMAIN>.workers.dev
   ```
   `*.<SUBDOMAIN>.workers.dev` erlaubt die Vorschau-Adressen aller eigenen Worker.
   Für lokales Testen zusätzlich `localhost, cms.netlify.com`.
3. In der `admin/config.yml` der Website:
   ```yaml
   backend:
     name: github
     repo: owner/repo
     base_url: https://sveltia-cms-auth.<SUBDOMAIN>.workers.dev
   ```

Anmelden können sich alle, die Schreibrechte am jeweiligen Repo haben – und nur für Repos,
auf denen die App installiert ist.

## Updates

Welcher Stand des Originals läuft, steht in `package.json` (Commit-Hash hinter `#`).
Neuere Stände: https://github.com/sveltia/sveltia-cms-auth/commits/main

```bash
npm install "sveltia-cms-auth@git+https://github.com/sveltia/sveltia-cms-auth.git#<neuer-hash>"
```

`package.json` und `package-lock.json` committen und pushen – Cloudflare deployt den Worker selbst.

## Lokal testen

```bash
npm install
printf 'GITHUB_CLIENT_ID=test\nGITHUB_CLIENT_SECRET=test\nALLOWED_DOMAINS=localhost\n' > .dev.vars
npx wrangler dev
```

`/auth?provider=github&site_id=localhost` sollte zu GitHub weiterleiten, jede andere Domain wird
abgewiesen. `.dev.vars` ist in `.gitignore`.
