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
3. **Variablen:**
   - `GITHUB_CLIENT_ID` und `ALLOWED_DOMAINS` stehen in `wrangler.toml` unter `[vars]`.
     Jeder Deploy setzt sie so; Änderungen im Dashboard würden beim nächsten Deploy überschrieben.
   - `GITHUB_CLIENT_SECRET` nur im Cloudflare-Dashboard (sveltia-cms-auth → Settings →
     Variables and Secrets), Typ **Secret**. Es bleibt bei Deploys erhalten.

Das Client Secret gehört nur in Cloudflare, nie in ein Repository. Die Client ID ist nicht geheim.

## Eine Website anschließen

1. GitHub → Settings → Applications → *Installed GitHub Apps* → die App → *Configure* →
   das Repo der Website hinzufügen.
2. In `wrangler.toml` die Domain(s) der Website an `ALLOWED_DOMAINS` anhängen, kommagetrennt,
   committen und pushen (Cloudflare deployt automatisch), z. B.:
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


## Fehlerbehebung

**„Sie haben keinen Zugriff auf das Repository …“ direkt nach dem Login:** Der Login hat geklappt,
aber die GitHub App ist für dieses Repo nicht installiert. Ein Login über eine GitHub App sieht nur
Repos, auf denen die App installiert ist – auch eigene. Bei privaten Repos antwortet GitHub dann so,
als gäbe es das Repo nicht. Abhilfe: github.com/settings/installations → die App → *Configure* →
Repo hinzufügen → *Save*, dann im CMS neu anmelden. Wurden die Berechtigungen der App nachträglich
geändert, müssen sie dort zusätzlich bestätigt werden.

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
