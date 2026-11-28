# OMNI 1.2.0

OMNI est un lanceur local pour Windows : jeux, applications, streaming et
navigation dans une seule interface sombre, en français.

Cette version transforme OMNI en véritable application Windows installable.

## Nouveautés

- **Fenêtre native** WinForms + WebView2 : OMNI a sa propre icône, son nom et
  son identité dans la barre des tâches. Ce n'est plus une fenêtre Chrome.
- **Installateur Windows** : installation par utilisateur dans
  `%LOCALAPPDATA%\Programs\OMNI`, raccourcis Bureau et menu Démarrer,
  désinstalleur.
- **Serveur autonome inclus** : `OMNI-Server.exe` est embarqué dans
  l'installateur. **Python n'est plus nécessaire** pour utiliser OMNI.
- **Mode tray** : la croix masque OMNI dans la zone de notification. Clic droit
  sur l'icône pour rouvrir, activer le démarrage avec Windows ou quitter.
- **Démarrage avec Windows** : option disponible dans le menu de l'icône tray.
- **Mémoire de la fenêtre** : taille, position et état maximisé sont conservés.
- **Instance unique** : relancer OMNI réactive la fenêtre existante.
- **Divertissement** : YouTube, Crunchyroll, ADN et Spotify Web s'ouvrent avec
  ta session dans une fenêtre Chrome dédiée.
- **Navigateur OMNI** : adresse, vidéo ou recherche dans un profil local
  persistant.

## Installation

1. Télécharge **`OMNI-Setup-1.2.0.exe`** ci-dessous.
2. Double-clique sur le fichier.
3. Suis l'assistant, puis lance OMNI depuis le raccourci du Bureau ou du menu
   Démarrer.

L'installation ne demande pas de droits administrateur.

### Prérequis

- Windows 10 ou 11, 64 bits.
- Microsoft Edge WebView2, normalement déjà installé avec Edge. Si absent,
  l'installateur propose la page de téléchargement.

### Avertissement SmartScreen

L'exécutable n'est pas signé numériquement. Windows peut afficher un
avertissement SmartScreen. Clique sur **Informations complémentaires**, puis
sur **Exécuter quand même**.

### Vérifier le fichier

SHA-256 de `OMNI-Setup-1.2.0.exe` :

```text
D15425133F8AA224AD24196EA35B8DE70567647110DC62837A91EF354A5280D5
```

Sous PowerShell :

```powershell
Get-FileHash .\OMNI-Setup-1.2.0.exe -Algorithm SHA256
```

La valeur doit être identique.

## Épingler dans la barre des tâches

1. Lance OMNI.
2. Fais un clic droit sur l'icône OMNI dans la barre des tâches.
3. Choisis **Épingler à la barre des tâches**.

OMNI possède son propre identifiant d'application : il n'est pas regroupé avec
Chrome ni avec Python.

## Notes

- Les services de streaming (YouTube, Crunchyroll, ADN, Spotify Web) utilisent
  encore une fenêtre Chrome dédiée, car la lecture DRM l'exige. Le lanceur
  lui-même est bien natif.
- OMNI ne stocke jamais tes mots de passe. Les sessions sont conservées dans
  le profil Chrome local `cache/web-profile`.
- Aucune télémétrie, aucun compte OMNI, aucun serveur distant. Le serveur
  local n'écoute que sur `127.0.0.1`.

## Désinstallation

Paramètres Windows → Applications → OMNI → Désinstaller, ou le raccourci
« Désinstaller OMNI » du menu Démarrer.

`config.json` est conservé pour retrouver tes favoris en cas de réinstallation.
Supprime le dossier `%LOCALAPPDATA%\Programs\OMNI` pour repartir de zéro.

## Fichiers

- `OMNI-Setup-1.2.0.exe` — installateur Windows (recommandé)
- `SHA256SUMS.txt` — empreinte du fichier

Bon lancement !
