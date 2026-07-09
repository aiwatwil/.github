# Bijdragen

Deze organisatie hoort bij **aiwatwilt**, een kleine studio. De meeste repositories zijn privé en worden door het team onderhouden; externe bijdragen zijn welkom waar een repository openbaar is.

## Werkwijze

- Werk via een **feature-branch** en open een **pull request** — push niet direct naar `main`.
- Branch-prefix: `bart/…`, `sven/…` of `agent/<onderwerp>`.
- **Nederlandstalige** commits en PR-omschrijvingen; technische termen mogen Engels.
- Houd wijzigingen klein en reviewbaar.

## Kwaliteit & veiligheid

- **Nooit** secrets committen (`.env`, `.dev.vars`, tokens, sleutels, credentials). Onze code-repositories draaien `gitleaks` als pre-commit hook én in CI — een lek laat de build falen.
- Committeerde je per ongeluk een secret? **Roteer of trek het in.** De regel weghalen is niet genoeg: git onthoudt de history.
- **Mock-eerst:** niets tegen echte klant-endpoints vóór akkoord.

Zie ook de repository-specifieke `AGENTS.md` (spelregels) en `HANDOFF.md` (laatste stand) waar aanwezig.
