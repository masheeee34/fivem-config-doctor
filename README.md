# <img src="assets/logo.png" width="48" height="48" align="center" /> FiveM Config Doctor


**Scan your FiveM `resources` folder and instantly find the config errors that stop your server from booting — missing manifests, broken dependencies, missing files, and more.**

Drag your folder in, get a clear report in seconds. Native Windows 11 interface. No install, single `.exe`.

![FiveM Config Doctor Scan Screen](assets/cover_1_scan.png)
![FiveM Config Doctor Settings Screen](assets/cover_2_results.png)

> 🇫🇷 *Version française plus bas — [aller à la version FR](#-fivem-config-doctor-fr)*

---

## What it detects

- **Missing `fxmanifest.lua` / `__resource.lua`** — resources without a manifest that won't start
- **Broken dependencies** — a resource requires another that isn't installed
- **Missing referenced files** — files listed in the manifest (`client_scripts`, `server_scripts`, `files`, `ui_page`) that don't exist on disk
- **Resources not started** — resources present in the folder but never `ensure`d in your `server.cfg`
- **Duplicate resources** — same resource name in different paths, causing start conflicts

## Built for real servers

- ✅ Works with **escrow-protected** resources (Tebex) **and** open-source ones — **zero false positives**
- ✅ Handles modern manifests: `games { }`, recursive globs (`**`), system dependencies (`/onesync`, `/server`)
- ✅ Tested against the most-used resources of the 2026 ecosystem (`ox_lib`, QBCore, Qbox…)

## Free vs Pro

| Feature | Free | Pro |
|---|:---:|:---:|
| Full folder scan | ✅ | ✅ |
| Complete error report on screen | ✅ | ✅ |
| Escrow & open-source support | ✅ | ✅ |
| **Export report to file** | ❌ | ✅ |
| **One-click "Generate missing manifests"** | ❌ | ✅ |
| Free updates | ✅ | ✅ |

👉 **Get the Pro version:** [aymanediscord.gumroad.com/l/fivem-config-doctor](https://aymanediscord.gumroad.com/l/fivem-config-doctor)

## How to use

1. Download and run `FiveMConfigDoctor.exe` (see the note below on first launch).
2. Drag your server's `resources` folder onto the window (or click **Browse**).
3. Read the report. Each issue shows the severity, the resource, what's wrong, and the file path.
4. *(Pro)* Export the report, or auto-generate the missing manifests.

## ⚠️ First launch: SmartScreen warning

Windows may show a blue *"Windows protected your PC"* screen on first launch. This is **normal** for indie tools that aren't code-signed — it doesn't mean the app is unsafe.

To run it: click **More info** → **Run anyway**.

## Requirements

- Windows 10 / 11 (64-bit)
- No .NET install needed — everything is bundled in the `.exe`.

## Feedback

Found a bug or a false positive? Open an [issue](../../issues) with your manifest and I'll look into it.

---
---

# <img src="assets/logo.png" width="48" height="48" align="center" /> 🇫🇷 FiveM Config Doctor (FR)

**Scannez votre dossier `resources` FiveM et trouvez instantanément les erreurs de config qui empêchent votre serveur de démarrer — manifests manquants, dépendances cassées, fichiers introuvables, et plus.**

Glissez votre dossier, obtenez un rapport clair en quelques secondes. Interface Windows 11 native. Aucune installation, un seul `.exe`.

![Interface Scan](assets/cover_1_scan.png)
![Interface Parametres](assets/cover_2_results.png)

## Ce que l'outil détecte

- **`fxmanifest.lua` / `__resource.lua` manquant** — les ressources sans manifest qui ne démarrent pas
- **Dépendances cassées** — une ressource en requiert une autre qui n'est pas installée
- **Fichiers référencés manquants** — des fichiers listés dans le manifest (`client_scripts`, `server_scripts`, `files`, `ui_page`) absents du disque
- **Ressources non démarrées** — présentes dans le dossier mais jamais `ensure` dans votre `server.cfg`
- **Ressources en double** — même nom dans des chemins différents, source de conflits au démarrage

## Conçu pour les vrais serveurs

- ✅ Compatible ressources **escrow** (protégées Tebex) **et** open-source — **zéro faux positif**
- ✅ Gère les manifests modernes : `games { }`, globs récursifs (`**`), dépendances système (`/onesync`, `/server`)
- ✅ Testé sur les ressources les plus utilisées de l'écosystème 2026 (`ox_lib`, QBCore, Qbox…)

## Gratuit vs Pro

| Fonctionnalité | Gratuit | Pro |
|---|:---:|:---:|
| Scan complet du dossier | ✅ | ✅ |
| Rapport d'erreurs complet à l'écran | ✅ | ✅ |
| Support escrow & open-source | ✅ | ✅ |
| **Export du rapport en fichier** | ❌ | ✅ |
| **Génération des manifests manquants en un clic** | ❌ | ✅ |
| Mises à jour gratuites | ✅ | ✅ |

👉 **Obtenir la version Pro :** [aymanediscord.gumroad.com/l/fivem-config-doctor](https://aymanediscord.gumroad.com/l/fivem-config-doctor)

## Comment l'utiliser

1. Téléchargez et lancez `FiveMConfigDoctor.exe` (voir la note ci-dessous sur le premier lancement).
2. Glissez le dossier `resources` de votre serveur sur la fenêtre (ou cliquez sur **Parcourir**).
3. Lisez le rapport. Chaque anomalie affiche la sévérité, la ressource, le problème, et le chemin du fichier.
4. *(Pro)* Exportez le rapport, ou générez automatiquement les manifests manquants.

## ⚠️ Premier lancement : avertissement SmartScreen

Windows peut afficher un écran bleu *« Windows a protégé votre ordinateur »* au premier lancement. C'est **normal** pour un outil indépendant non signé numériquement — ça ne veut pas dire que l'app est dangereuse.

Pour le lancer : cliquez sur **Informations complémentaires** → **Exécuter quand même**.

## Configuration requise

- Windows 10 / 11 (64 bits)
- Aucune installation de .NET requise — tout est embarqué dans le `.exe`.

## Retours

Un bug ou un faux positif ? Ouvrez une [issue](../../issues) avec votre manifest et j'y jetterai un œil.

---

*FiveM Config Doctor — v1.0.0*
