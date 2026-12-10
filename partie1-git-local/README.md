# TP1 — Partie 1 : Git en local

## Q1–Q2 — Installation
Git for Windows téléchargé sur https://git-scm.com/download/win, options par défaut, cases « Launch Git Bash » et « View Release Notes » cochées à la fin.

## Q3–Q4 — ReleaseNotes.html
Ce fichier contient les **notes de version de Git for Windows** : pour chaque version (ici v2.56.1(2)), les nouveautés, les bugs corrigés, les problèmes connus et les licences.

## Q5 — La console Git Bash
- **a.** Git Bash est un terminal Bash (environnement **UCRT64**, successeur de MinGW64) qui permet d'utiliser Git et les commandes Unix (`ls`, `touch`, `cat`, `mkdir`, `rm`…) sous Windows.
- **b.** `cmd` est l'interpréteur natif de Windows (`dir`, `copy`, `del`…) et ne connaît pas les commandes Unix. Git fonctionne dans les deux car il a été ajouté au PATH.

## Q6–Q7 — `git --version`
```
git version 2.56.1.windows.2
```
Même résultat dans Git Bash et dans l'invite de commande Windows.

## Q8 — `git config --list`
- **a.** Affiche tous les paramètres de configuration actifs (`clé=valeur`). Avec `--show-origin`, on voit qu'ils proviennent de `C:/Program Files/Git/etc/gitconfig` (system) et de `C:/Users/hp^/.gitconfig` (global).
- **b.** Aucune ligne `core.editor` : l'éditeur par défaut est **Vim**.

## Q9 — `git config --system` / `--global` / `--local`
- `--system` et `--global` seuls : `error: no action specified` (il manque une action : `--list`, `--edit` ou une clé).
- `--local` : `fatal: --local can only be used inside a git repository`.

## Q10 — Fichier de configuration system
Dans cette version, il se trouve dans `C:\Program Files\Git\etc\gitconfig` (et non plus `mingw64\etc`).
- **a.** Il n'a **aucune extension** : c'est un fichier texte au format INI.
- **b.** Sections `[diff "astextplain"]`, `[filter "lfs"]`, `[http] sslBackend = schannel`, `[core] autocrlf/fscache/symlinks`, `[pull] rebase = false`, `[credential] helper = manager`, `[init] defaultBranch = master`.
- **c–d.** `git config --system --edit` ouvre **ce même fichier** (`/etc/gitconfig`, 21 lignes) dans l'éditeur par défaut (Vim).

## Q11 — Fichier global
- **a.** `.gitconfig` dans `C:\Users\hp^\`.
- **b.** Section `[user]` avec `name` et `email`.
- **c–d.** `git config --global --edit` ouvre **ce même fichier** (`~/.gitconfig`).

## Q12 — Différence entre les deux fichiers
| | system | global |
|---|---|---|
| Emplacement | `C:\Program Files\Git\etc\gitconfig` | `C:\Users\hp^\.gitconfig` |
| Portée | tous les utilisateurs de la machine | l'utilisateur courant |
| Contenu | réglages techniques (core, http, credential, lfs) | réglages personnels (identité) |

Le niveau le plus précis l'emporte : local > global > system.

## Q13
`git config --list` affiche la **réunion** des deux fichiers (system puis global).

## Q14 — `git config --local --edit`
`fatal: --local can only be used inside a git repository` : le niveau local n'existe que dans un dépôt.

## Q15–Q16 — Identité
```bash
git config --global user.name "Ghita Jourane"
git config --global user.email "gjourane@gmail.com"
git config --global user.name    # -> Ghita Jourane
git config --global user.email   # -> gjourane@gmail.com
```
Ces commandes définissent l'identité inscrite dans chaque commit ; sans valeur, elles affichent la valeur enregistrée.

## Q17
`git config --list` affiche maintenant aussi `user.name` et `user.email`.

## Q18
Le fichier `.gitconfig` contient la section `[user]` ; `git config --global --edit` ouvre exactement ce contenu : les commandes `git config` écrivent dans ce fichier.

## Q19–Q21 — `git init` depuis cmd et depuis Git Bash
- `Initialized empty Git repository in C:/Users/hp^/MyGitCMD/.git/` : un **dossier caché `.git`** est créé (visible avec `dir /a` ou en affichant les éléments masqués). C'est le dépôt local.
- Même résultat dans Git Bash ; en plus, l'invite affiche **`(master)`**.
- Relancer `git init` dans un dépôt existant affiche `Reinitialized existing Git repository` (rien n'est effacé).

## Q22 — Suppression
```bash
rm -rf MyGitCMD MyGitMW
```

## Q23–Q24 — HelloGit
```bash
mkdir hellogit && cd hellogit && git init
```
L'invite affiche **`(master)`** : premier dépôt créé.

## Q25 — `git status`
`On branch master`, `No commits yet`, `nothing to commit`.

## Q26–Q27
```bash
touch README.txt
echo "Hi Git, I'm using you" > README.txt
git status
```
`touch` crée un fichier vide (ou met à jour sa date). `README.txt` apparaît en rouge sous **Untracked files** : non suivi.

## Q28 — `git add README.txt`
Le fichier passe en vert sous **Changes to be committed: new file** : il est dans l'**index**.

## Q29 — `git rm --cached README.txt`
`rm 'README.txt'` : le fichier est retiré de l'index sans être supprimé du disque ; il redevient **Untracked**.

## Q30–Q31
`secondfile.txt` et `index.html` créés : les 3 fichiers sont non suivis.

## Q32
`git add secondfile.txt` : seul ce fichier est indexé.

## Q33–Q34
`git add *.txt` indexe `README.txt` et `secondfile.txt` ; `index.html` reste non suivi.

## Q35 — `git add .`
Les 3 fichiers sont indexés. `git add` sert à choisir ce qui ira dans le prochain commit (zone de préparation).

## Q36 — `git commit`
- L'éditeur s'ouvre (`.git/COMMIT_EDITMSG`) ; les lignes `#` sont des commentaires.
- Fermé sans message : `Aborting commit due to empty commit message.` ; `git status` : rien n'a changé.
- 7e ligne décommentée (`Initial commit`) :
```
[master (root-commit) d5e32d1] Initial commit
 3 files changed, 1 insertion(+)
```
- `git status` : `nothing to commit, working tree clean`.

## Q37 — Modification de README.txt
`Changes not staged for commit: modified: README.txt`.

## Q38 — `git commit`
`no changes added to commit` : un commit n'enregistre que l'index.

## Q39–Q40
```bash
git add *
git commit -m "Readme file was changed"   # [master 84f5199]
```
`-m` donne le message directement, sans ouvrir l'éditeur.

## Q41 — `.gitignore`
Liste les fichiers et dossiers que Git doit ignorer (logs, builds, secrets).

## Q42–Q45
`log.txt` apparaît non suivi, puis **disparaît de `git status`** après l'ajout de `log.txt` dans `.gitignore`.

## Q46
`mkdir Build` : `Build` n'apparaît pas, **Git ne suit pas les dossiers vides**.

## Q47–Q48
Avec `Build/conf.txt`, `Build/` apparaît dans les fichiers non suivis.

## Q49–Q50
Après l'ajout de `/Build` dans `.gitignore`, le dossier est ignoré. `git add` sans argument : `Nothing specified, nothing added.` Commit `a8b2f88 changed` (ajout de `.gitignore`).

## Q51 — `git branch firstBranch`
La branche est créée mais on reste sur master (`On branch master`).

## Q52 — `git checkout firstBranch`
`Switched to branch 'firstBranch'`, l'invite affiche `(firstBranch)` : la commande change de branche.

## Q53–Q56
`Secondhtlmfile.html` non suivi, `index.html` modifié ; commit `eac9fe1 from branch` **sur firstBranch uniquement**.

## Q57 — `git checkout master`
`Secondhtlmfile.html` disparaît et `index.html` est vide : Git restaure l'état de master.

## Q58 — `git checkout firstBranch`
Le fichier réapparaît et `index.html` contient `<h1>Hello from firstBranch</h1>`.

## Q59 — `git merge firstBranch`
```
Updating a8b2f88..eac9fe1
Fast-forward
```
master n'avait pas évolué depuis la création de firstBranch : Git **avance simplement le pointeur** de master (fast-forward), sans commit de fusion, donc sans éditeur.
```
* eac9fe1 (HEAD -> master, firstBranch) from branch
* a8b2f88 changed
* 84f5199 Readme file was changed
* d5e32d1 Initial commit
```
