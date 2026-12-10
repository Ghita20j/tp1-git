# TP1 — Partie 2 : GitHub

Dépôt : **https://github.com/Ghita20j/HelloGit**

## Q1–Q4 — Création du dépôt
Compte GitHub `Ghita20j`, nouveau dépôt `HelloGit` (Public, sans README). La page propose : *Quick setup* (URL HTTPS/SSH), *create a new repository on the command line*, *push an existing repository from the command line*, *import code from another repository*.

## Q5–Q8 — Dépôt distant
```bash
git remote                     # (vide)
git remote add origin https://github.com/Ghita20j/HelloGit.git
git remote                     # origin
git remote -v                  # URL en (fetch) et (push)
```

## Q9–Q10 — Push
```bash
git push -u origin master
# * [new branch] master -> master
# branch 'master' set up to track 'origin/master'.
```
Authentification par le navigateur (Git Credential Manager). Sur GitHub, tous les fichiers apparaissent avec leur dernier commit ; `log.txt` et `Build/` sont absents car ignorés. `-u` lie la branche locale à `origin/master`.

## Q11–Q12 — Onglets du dépôt
- **Code** : fichiers, branches, historique, URL de clonage
- **Issues** : suivi des bugs et des tâches
- **Pull requests** : demandes de fusion avec revue de code
- **Actions** : CI/CD
- **Projects** : tableaux de gestion de projet
- **Wiki** : documentation
- **Security / Insights / Settings** : sécurité, statistiques, paramètres

## Q13–Q16
```bash
echo "Modifie depuis mon PC" >> README.txt
git add README.txt
git commit -m "Update README"      # 04d4c6e
```
Sur GitHub, README.txt **n'a pas changé** : le commit n'existe que dans le dépôt local.

## Q17 — `git push`
`eac9fe1..04d4c6e master -> master` : la modification apparaît sur GitHub.

## Q18–Q19 — Markdown
```bash
git mv README.txt README.md
echo "<h1>My App </h1>" >> README.md
git add . && git commit -m "Rename README to Markdown" && git push   # c2fea42
```
GitHub **affiche le README.md mis en forme** sous la liste des fichiers (« My App » en titre).

## Q20–Q24 — Clone
```bash
mkdir CloneHelloGit && cd CloneHelloGit
git clone https://github.com/Ghita20j/HelloGit.git
```
Le clone contient tous les fichiers et le dossier `.git` avec tout l'historique ; `origin` est configuré automatiquement.

## Q25–Q26 — Pull
`index.html` modifié sur GitHub (commit `7159ae8` « Add paragraph to index.html »), puis :
```
git pull
Updating c2fea42..7159ae8
Fast-forward
 index.html | 1 +
```
`git pull` = `git fetch` + `git merge` : `index.html` contient la ligne ajoutée en ligne.

## Q27
`git pull` : `Already up to date.`

## Q28–Q33 — Historique
| Commande | Résultat |
|---|---|
| `git log` | tous les commits : hash SHA-1, auteur, date, message |
| `git log index.html` | seulement les commits qui ont modifié ce fichier |
| `git log --oneline` | une ligne par commit : hash court + message |
| `git log --graph` | graphe ASCII des branches |
| `git log --oneline --graph` | version compacte avec graphe |
| `git log -1` | le dernier commit seulement |

## Q34 — `git gui` et gitk
**Git Gui** : zones *Unstaged Changes*, *Staged Changes (Will Commit)*, diff, *Commit Message* (case *Amend Last Commit*), boutons Rescan, Stage Changed, Sign Off, Commit, Push.

**gitk** (*Repository → Visualize All Branch History*) :
- liste des commits avec graphe et étiquettes `master` / `remotes/origin/master`, auteur, date ;
- SHA1 du commit sélectionné, recherche ;
- détail du commit (auteur, committer, parent, branches) et diff (lignes ajoutées en vert avec `+`) ;
- vues *Patch* (fichiers modifiés) et *Tree* (arborescence).
