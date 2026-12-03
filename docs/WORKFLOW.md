# Arbeitsablauf: was du wann in welchem Tool tust

Diese Anleitung ist zum Abhaken. Sie sagt dir für jede Phase, **in welchem Tool** du bist, **was du selbst tust** und **was Claude tut**. Die Details stehen in den Skills (`.claude/skills/`) und in `docs/setup.md`. Hier steht nur die Reihenfolge.

> ⚠️ **Stand:** Das Template ist gebaut, aber noch in keinem echten Projekt komplett durchlaufen. Schritte mit ⚠️ sind bisher ungetestet. Wenn dort etwas hakt, ist das ein Fehler im Template, nicht bei dir: notieren und im Template-Repo beheben.

**Kurz gemerkt:** Du tippst Befehle in Claude Code. Claude sagt dir am Ende jedes Schritts, welcher Befehl als Nächstes dran ist. Weißt du nicht weiter: `/status`.

---

## Die Tools und wofür du sie brauchst

| Tool | Wofür | Wie oft |
| --- | --- | --- |
| **GitHub** (github.com) | Repo anlegen, Pull Requests ansehen und mergen, Produktions-Migration freigeben | bei jedem Merge |
| **VS Code mit Claude Code** | Hier passiert die Arbeit: du tippst `/kickoff`, `/spec PROJ-1` usw., Claude schreibt Code, Tests, Doku und öffnet PRs | ständig |
| **Vercel** (vercel.com) | Hostet die App. Baut für jeden PR eine Preview (Test-Umgebung), Produktion deployt der Release-Workflow | einmal einrichten, danach nur bei Problemen |
| **Supabase** (supabase.com) | Datenbank und Login. Zwei Projekte: `staging` (lokal und Previews) und `prod` | einmal einrichten, danach nur zum Nachsehen |
| **Browser** | Preview durchklicken beim Review | pro Feature |

Faustregel: **Du arbeitest in VS Code und klickst in GitHub.** Vercel und Supabase siehst du nach `/foundation` kaum noch.

---

## 0. Einmalig pro Rechner

Nur beim allerersten Mal, nicht pro Projekt.

- [ ] Node.js 22 oder neuer installiert: `node -v`
- [ ] Git installiert: `git --version`
- [ ] GitHub CLI installiert und angemeldet: `gh auth login`, prüfen mit `gh auth status`
- [ ] VS Code mit der Erweiterung **Claude Code** installiert und angemeldet
- [ ] Konten vorhanden: GitHub (für private Repos mit Branch-Schutz: **GitHub Pro**), Vercel (am besten „Continue with GitHub“), Supabase

---

## 1. Neues Projekt starten

Dauer: ein Nachmittag beim ersten Mal. Ergebnis: eine leere App, die auf Preview und Produktion läuft.

### 1a. Repo anlegen (GitHub)

- [ ] Im Template-Repo **Use this template → Create a new repository**
- [ ] Name vergeben, **Private** wählen (Empfehlung, mit GitHub Pro)
- [ ] Optional, nur wenn du Claude auch in der Cloud (claude.ai/code) am Repo arbeiten lassen willst: die Claude GitHub App für das neue Repo freigeben (https://github.com/apps/claude/installations/select_target)

### 1b. Lokal einrichten (VS Code)

- [ ] In VS Code: **Source Control → Clone Repository** (oder im Terminal `git clone <url>`) und den Ordner öffnen
- [ ] Im VS-Code-Terminal: `npm ci`
- [ ] `cp .env.example .env.local` (die Werte trägst du erst bei `/foundation` ein)
- [ ] Claude Code öffnen (Claude-Symbol in der Seitenleiste)

### 1c. Idee klären: `/kickoff` (Claude Code)

- [ ] Eingeben: `/kickoff Ich möchte … bauen`
- [ ] Fragen beantworten. Claude stellt eine Frage pro Nachricht und schlägt jeweils eine Antwort vor. Wichtig sind: Datenbank und Login ja/nein, Gestaltung, Domain.
- [ ] PRD und Feature-Liste ansehen und korrigieren lassen, bis es passt

Claude legt dabei den Branch `docs/kickoff` an, schreibt `docs/PRD.md` und `features/PROJ-*.md` und öffnet einen Pull Request.

### 1d. Kickoff mergen (GitHub)

- [ ] PR auf GitHub öffnen, warten bis der Check `checks` grün ist
- [ ] **Squash and merge**
- [ ] Zurück in VS Code: `git switch main && git pull`

### 1e. Fundament: `/foundation` (Claude Code, dazwischen Browser)

Das ist der längste Schritt. Claude führt dich durch `docs/setup.md` und wartet nach jedem Browser-Schritt auf dein „erledigt“.

- [ ] Eingeben: `/foundation`
- [ ] **Architektur:** Claude schreibt `docs/architecture.md` und `docs/decisions.md`. Lesen, zustimmen oder korrigieren.
- [ ] **Grundgerüst:** Claude richtet shadcn/ui, Layout und ggf. Login ein. Du musst nichts tun.
- [ ] **Supabase** (nur wenn das PRD eine Datenbank vorsieht), im Browser:
  - [ ] Projekt `<name>-staging` anlegen, Werte notieren (Ref, Passwort, URL, Key)
  - [ ] Projekt `<name>-prod` anlegen, gleiche Region, Werte notieren
  - [ ] Access Token anlegen (Account → Access Tokens)
  - [ ] Bei Login: Site URL und Redirect URLs eintragen (genau wie in `docs/setup.md`, Abschnitt 2)
  - [ ] Staging-Werte in `.env.local` eintragen (das machst **du**, Claude darf `.env`-Dateien nicht lesen)
- [ ] **Vercel**, im Browser:
  - [ ] **Add New → Project**, Repo importieren, nichts ändern
  - [ ] Im VS-Code-Terminal: `npx vercel login` und `npx vercel link`
  - [ ] Umgebungsvariablen für Preview und Production setzen (Tabelle in `docs/setup.md`, Abschnitt 3)
  - [ ] Protection Bypass for Automation: Secret erzeugen
  - [ ] Token für den Release-Workflow anlegen
- [ ] **GitHub-Secrets:** Claude setzt sie mit `gh secret set`, du gibst die Werte ein, wenn er fragt. Er prüft mit `gh secret list`.
- [ ] **Sperren:** Claude aktiviert Branch-Schutz für `main` und die Umgebung `production` mit dir als Freigeber. Du stimmst zu.
- [ ] ⚠️ **Erstes Deployment:** Claude öffnet den PR `chore/foundation`. Auf GitHub prüfen, dass `checks` und `e2e-preview` grün sind und Vercel eine Preview-URL kommentiert hat.
- [ ] PR mergen (GitHub oder Claude sagen: „merge“)
- [ ] ⚠️ Release-Workflow läuft durch (GitHub → Actions → Release). `<produktions-url>/api/health` zeigt `"env":"production"`.

**Fertig, wenn:** Preview und Produktion laufen und `main` geschützt ist. Ab hier keine Einrichtungsarbeit mehr.

---

## 2. Ein Feature umsetzen

Gilt für jedes Feature aus dem Backlog und für neue Anforderungen. Ein Feature = ein Branch = ein Pull Request. Du bleibst die ganze Zeit in Claude Code, außer beim Durchklicken der Preview und beim Mergen.

| # | Du tippst | Du tust | Claude tut | Status danach |
| --- | --- | --- | --- | --- |
| 1 | `/status` | lesen, welches Feature dran ist | zeigt Stand und empfiehlt den nächsten Befehl | |
| 2 | `/spec PROJ-X` (oder `/spec neu <Name>`) | Fragen beantworten, Entwurf freigeben | Branch `feat/PROJ-X-…`, Spec mit Akzeptanzkriterien | `specified` |
| 3 | `/tests PROJ-X` | kurz ansehen, dass die Tests „aus dem richtigen Grund“ rot sind | ein Test pro Kriterium, Draft-PR auf GitHub | `in-build` |
| 4 | `/build PROJ-X` | warten, bei Rückfragen antworten | Code, ggf. Migration, bis alle Checks grün sind, PR „ready“ | `in-review` |
| 5 | `/review PROJ-X` | ⚠️ Preview im Browser nach Claudes Klickliste durchgehen, auch am Handy, Auffälligkeiten melden | Prüfung durch den Reviewer-Agent, Prüfbericht in Spec und PR | `in-review` oder zurück `in-build` |
| 6 | `/release PROJ-X` | ⚠️ bei Migrationen: auf GitHub freigeben (siehe Abschnitt 3) | Merge, Deployment, Smoke-Test, Status-PR | `live` |

Checkliste pro Feature:

- [ ] `/status`
- [ ] `/spec PROJ-X`, Spec freigegeben
- [ ] `/tests PROJ-X`, Draft-PR existiert
- [ ] `/build PROJ-X`, alle Checks grün, Preview-URL bekommen
- [ ] `/review PROJ-X`, Preview selbst durchgeklickt
- [ ] Befunde? Dann `/build PROJ-X` (Fix-Modus) und danach wieder `/review PROJ-X`
- [ ] Medium/Low-Befunde entschieden: jetzt beheben, in den Backlog oder bewusst akzeptieren
- [ ] `/release PROJ-X`

Wichtig:

- **Den nächsten Schritt startest du.** Claude schlägt ihn vor, führt ihn aber nicht selbst aus.
- **Ändert sich während des Baus eine Anforderung:** `/spec PROJ-X` erneut aufrufen, nicht Claude „einfach mal“ ändern lassen. Sonst passen Spec, Tests und Code nicht mehr zusammen.
- **`/kickoff`, `/foundation` und `/release` musst du selbst eintippen.** Claude ruft diese drei nie von sich aus auf.

---

## 3. Release und Deployment

`/release PROJ-X` ist deine Freigabe. Ab da läuft alles über GitHub Actions.

- [ ] In Claude Code: `/release PROJ-X`
- [ ] Claude prüft: Prüfbericht ohne offene Critical/High, Checks grün, Branch aktuell
- [ ] Enthält der PR Migrationen mit `drop`, `rename` oder Typwechsel, zeigt Claude sie dir. **Genau lesen**, das ist der einzige Schritt, den man nicht per Klick zurücknehmen kann.
- [ ] Claude merged den PR, der Workflow **Release** startet (GitHub → Actions)
- [ ] ⚠️ **Nur mit Migrationen:** Der Job `migrate` wartet auf dich. Auf GitHub den Run öffnen → **Review deployments** → `production` anhaken → **Approve and deploy**
- [ ] ⚠️ Deployment und Smoke-Test laufen durch, ein Tag `release-…` wird gesetzt
- [ ] Claude öffnet einen kleinen PR `docs/PROJ-X-live` und merged ihn nach grünen Checks

Was wo passiert:

| Was | Wo | Wer |
| --- | --- | --- |
| Merge | GitHub | Claude, nach deinem `/release` |
| Migration Produktion | GitHub Actions → Supabase prod | du gibst frei |
| Deployment | GitHub Actions → Vercel | automatisch, erst nach der Migration |
| Smoke-Test | GitHub Actions gegen die Produktions-URL | automatisch |

Vercel deployt `main` bewusst **nicht** selbst (`vercel.json`). Ein Deployment kommt nur über den Release-Workflow, damit neuer Code nie vor der Migration live geht. Reine Doku-Änderungen lösen kein Deployment aus.

---

## 4. Fehler beheben

Erst klären, **wo** der Fehler auftaucht. Davon hängt der Weg ab.

### CI ist im PR rot (während `/build`)

- [ ] Nichts tun. `/build` behebt rote Checks selbst und hält nach drei erfolglosen Versuchen am selben Check an.
- [ ] Hält Claude an: Bericht lesen. Meist ist entweder die Spec unklar (`/spec PROJ-X`) oder ein Konto/Secret fehlt (`docs/setup.md`).
- [ ] Details selbst ansehen: im PR auf GitHub beim roten Check auf **Details**. Bei `e2e-preview` liegt der Playwright-Bericht als Artefakt im Run.

### Beim Review gefunden

- [ ] Befund steht im Prüfbericht der Spec
- [ ] `/build PROJ-X` (Fix-Modus, arbeitet nur die offenen Befunde ab)
- [ ] `/review PROJ-X`

### ⚠️ Release ist schiefgegangen

- **Migration fehlgeschlagen:** Es wurde nichts deployt, die alte Version läuft weiter.
  - [ ] Fehler im Log des Jobs `migrate` ansehen (GitHub → Actions)
  - [ ] Neuer Branch `fix/PROJ-X-…` mit einer **neuen** Migration. Bestehende Migrationen auf `main` nie ändern, der Hook blockiert das.
- **Deployment oder Smoke-Test fehlgeschlagen:** Die neue Version kann schon live sein.
  - [ ] **Sofort zurück:** Vercel → Deployments → vorheriges Deployment → **Instant Rollback** (oder `npx vercel rollback`)
  - [ ] Danach Fehler auf einem Branch `fix/PROJ-X-…` beheben

### Fehler in einem Feature, das schon live ist

Dafür gibt es keinen eigenen Befehl. Der Weg geht über die Spec, damit der Fehler danach durch einen Test abgedeckt ist:

- [ ] `/spec PROJ-X` mit dem Satz „Fehler: …, erwartet wäre …“. Claude legt den Branch `feat/PROJ-X-…-v2` an und ergänzt ein Akzeptanzkriterium, das den Fehler beschreibt. Status geht auf `specified`.
- [ ] `/tests PROJ-X` → der neue Test ist rot (der Fehler ist nachgewiesen)
- [ ] `/build PROJ-X` → `/review PROJ-X` → `/release PROJ-X`
- [ ] Ist es dringend und die Produktion kaputt: zuerst in Vercel per **Instant Rollback** zurück, dann in Ruhe den Weg oben gehen

---

## 5. Wieder einsteigen nach einer Pause

- [ ] VS Code öffnen, im Terminal `git switch main && git pull`
- [ ] In Claude Code: `/status`
- [ ] Den empfohlenen Befehl eintippen

`/status` liest PRD, Specs, offene PRs und deinen Branch und sagt dir genau einen nächsten Befehl. Du musst dir den Stand also nicht merken.

---

## Wenn etwas blockiert wird

Der Hook `.claude/hooks/guard.mjs` hält Claude an, wenn ein Schritt den Ablauf umgehen würde. Das ist Absicht:

| Meldung | Bedeutung | Was tun |
| --- | --- | --- |
| „Commits auf main sind nicht erlaubt“ | du bist auf `main` | Branch über den passenden Befehl anlegen lassen (`/spec`, `/kickoff`) |
| „Force-Push ist nicht erlaubt“ | Historie würde überschrieben | normal pushen, ggf. vorher `git pull` |
| „Zugriff auf .env-Dateien …“ | Claude soll keine Secrets sehen | Werte selbst in `.env.local` eintragen |
| „… ist schon auf main und damit ausgeliefert“ | eine ausgelieferte Migration würde geändert | `npm run db:new <name>` für eine neue Migration |
