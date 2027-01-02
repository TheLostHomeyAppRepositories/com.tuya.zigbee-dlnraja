# Digest automatique (P3048)

_Généré le 02/01/2027 13:09:39 (heure de Paris) par `scripts/automation/digest.cjs`, sans IA, sans envoi : ni mail, ni post, ni commentaire._

## Versions

| Branche | App | Version | Dernier statut Athom connu | Gate P3036 |
|---|---|---|---|---|
| master | com.dlnraja.tuya.zigbee | 9.0.1772 | 9.0.1772 #3845 test | n/a |
| stable-v5 | com.dlnraja.tuya.zigbee.stable | ? | 5.12.603 #478 test | n/a |
| bastien-home | com.dlnraja.tuya.zigbee.bastien | ? | 1.0.295 #302 test | n/a |

## Échecs CI (72 h)

- 2027-01-02 12:08 UTC · fail · Bastien Promote Upstream failed on master (Bastien → master (autonomous) / Fetch bastien-home: no-log)
- 2027-01-02 12:08 UTC · fail · OSS LAN Source Enrich failed on master (Backport strict-rule couples to stable-v5 / Checkout stable-v5: unknown)
- 2027-01-02 12:08 UTC · transient · Bastien Promote Upstream failed on master (Bastien → master (autonomous) / Fetch bastien-home: learned:Process completed with exit code)
- 2027-01-02 12:08 UTC · transient · Crash triage (P3097) failed on master (triage / One issue per signature (create or update counts): learned:Process completed with exit code)
- 2027-01-02 12:08 UTC · fail · Deploy Device Finder to GitHub Pages failed on master (deploy / Deploy to GitHub Pages (retry): unknown)
- 2027-01-02 12:08 UTC · fail · Apple Home coherence (P3362) failed on master (coherence (stable-v5) / Checkout branch: unknown)
- 2027-01-02 12:08 UTC · fail · Draft to Test Fleet (3 apps) failed on master (Draft→Test Stable / Run actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09: unknown)
- 2027-01-02 12:08 UTC · transient · Crash triage (P3097) failed on master (triage / One issue per signature (create or update counts): learned:Process completed with exit code)
- 2027-01-02 12:08 UTC · transient · Bastien Promote Upstream failed on master (Bastien → master (autonomous) / Fetch bastien-home: learned:Process completed with exit code)
- 2027-01-02 12:08 UTC · fail · Draft to Test Fleet (3 apps) failed on master (Draft→Test Bastien / Run actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09: unknown)
- 2027-01-02 12:08 UTC · fail · Bastien nightly backport (P3388) failed on master (Backport master fixes to bastien-home / Checkout bastien-home: code-or-test)
- 2027-01-02 12:08 UTC · transient · Crash triage (P3097) failed on master (triage / One issue per signature (create or update counts): learned:Process completed with exit code)
- 2027-01-02 12:08 UTC · fail · Draft to Test Fleet (3 apps) failed on master (Draft→Test Stable / Run actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09: unknown)
- 2027-01-02 12:08 UTC · fail · Safe Sync master → stable-v5 (P52) failed on master (Sync safe changes to stable-v5 / Checkout stable-v5: unknown)
- 2027-01-02 12:08 UTC · fail · Autonomy watchdog (P3097) failed on master (Personal-data guard (stable-v5) / Run actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09: unknown)

## Santé (7 jours)

- Combinaisons du paquet publié (platform-budget run 52742675865 du 2026-12-30) : **20114** / 17000 (marge -3114) ; plus gros driver climate_sensor = 1998 / 1008 (marge -990)
- Combinaisons brutes des sources (avant élagage prepare-publish, indicatif) : 843568 ; plus gros driver switch_1gang = 143994 ; 41 driver(s) au-dessus de 1008 avant élagage.
- Plafonds actifs dans auto-publish-on-push.yml : total 15500, par driver 1500, top-up 20000.
- Workflows rattrapés par une simple relance (instables) : aucun
- Échecs répétés (même signature ≥ 2) : Autonomous review 6b7f6cfbf7a6 ×4, Node 22 runtime tests 57f650364735 ×5, Node 22 runtime tests 351d901e2c87 ×2, Safe Sync master → stable-v5 (P52) a09254c97996 ×4, Draft to Test Fleet (3 apps) da4d8ca5dadf ×5, Bastien nightly backport (P3388) a160e0b500ea ×2, Apple Home coherence (P3362) dedcbf035a1e ×2
- Watchdog : 72 workflows planifiés, 5 alerte(s)
  - failing `bastien-promote-upstream.yml` : last 3 completed runs failed (newest https://github.com/TheLostHomeyAppRepositories/com.tuya.zigbee-dlnraja/actions/runs/53218988710)
  - failing `crash-triage.yml` : last 3 completed runs failed (newest https://github.com/TheLostHomeyAppRepositories/com.tuya.zigbee-dlnraja/actions/runs/53264194175)
  - failing `draft-to-test-fleet.yml` : last 3 completed runs failed (newest https://github.com/TheLostHomeyAppRepositories/com.tuya.zigbee-dlnraja/actions/runs/53284277455)
  - failing `safe-sync-stable.yml` : last 3 completed runs failed (newest https://github.com/TheLostHomeyAppRepositories/com.tuya.zigbee-dlnraja/actions/runs/53295027889)
  - repeated-failure `.github/workflows/safe-sync-stable.yml` : 4 failures in 72 h: Safe Sync master → stable-v5 (P52) failed on master (Sync safe changes to stable-v5 / Checkout stable-v5: unknown)

## Candidats de réponse (rien n'est publié automatiquement)

Aucun.

## Journal

41 ligne(s) sur 72 h dans `data/progress/automation-journal.jsonl`.

