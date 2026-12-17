## TP 07

### Étapes 4 et 5 - Durée du job et cache Maven

| Run     | Heure | Durée | Lien du run |
| ------- | ----- | ----- | ----------- |
| prévu   | /      | 20s      | /           |
| 1er run | 09:27:42      | 22s      | https://github.com/YoussefNSI/demo-cicd/actions/runs/50008833138/attempts/2            |
| 2e run  | 09:40:29      | 19s      | https://github.com/YoussefNSI/demo-cicd/actions/runs/50008833138/attempts/3            |

- 1er run (setup-java) : `maven cache is not found`
- 2e run (setup-java) : `Cache hit for: setup-java-Linux-x64-maven-d487742443d557c93d7fb93a80484cbf4450c57ce808688bc68ea41629cddc6f`
- Cause : le 1er run n'avait pas de cache, il a téléchargé les dépendances et l'étape Post de setup-java a sauvegardé `~/.m2` ; le 2e run (même `pom.xml`, donc même clé) l'a restauré. Gain de 3 s seulement : le projet a peu de dépendances et le cache ne pèse que 23 Mo.

### Étape 7 - Matrice et release 25

- Prédiction (14:03, avant le push) : `build (21)` ne passera pas, `build (25)` compilera encore.
- Résultat : prédiction correcte, `build (21)` rouge, `build (25)` vert.
- Erreur exacte de `build (21)` : `[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.15.0:compile (default-compile) on project demo-cicd: Fatal error compiling: error: release version 25 not supported -> [Help 1]`

### Étape 10 - Upload sans fichier

- Prédiction (14:48, avant le push) : `build (25)` sera vert, et le run ne contiendra aucun artifact.
- Résultat : prédiction correcte, job vert, 0 artifact dans le run.
- Ligne affichée par l'étape d'upload : `Warning: No files were found with the provided path: dossier-inexistant.. No artifacts will be uploaded.`
- Risque : un job vert sans artifact est un faux positif ; l'erreur ne se verra qu'en aval (Docker, déploiement), loin de sa cause. `if-no-files-found: error` la fait échouer tout de suite.

## TP 08
