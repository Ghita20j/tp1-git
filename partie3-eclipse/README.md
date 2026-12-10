# TP1 — Partie 3 : Git et Eclipse

Dépôt : **https://github.com/Ghita20j/HelloGitEclipse**
Code source du projet : [`HelloGit/src/ma/estem/git/`](HelloGit/src/ma/estem/git)

## Q1–Q2 — Installation d'EGit
*Help → Install New Software → Add* : `https://download.eclipse.org/egit/updates`. Catégories proposées : *Git integration for Eclipse*, *additional features*, *dependencies*, *Java implementation of Git* (JGit). EGit est déjà intégré dans « Eclipse IDE for Java Developers ».

## Q3 — Vue Git Repositories
*Window → Show View → Other… → Git → Git Repositories*.

## Q4 — Icônes de la vue
Collapse All ; Add an existing local Git repository ; Clone a Git repository ; Create a new local Git repository ; Link with Editor/Selection ; affichage hiérarchique ; menu de la vue.

## Q5–Q7 — Ajout du dépôt de la partie 1
*Add an existing local Git repository* → `C:\Users\hp^\hellogit`. Arborescence :
- **Branches** : *Local* (`master`, `firstBranch`) et *Remote Tracking* (`origin/master`)
- **Tags** : étiquettes de versions
- **References** : `HEAD`, `FETCH_HEAD`
- **Remotes** : `origin` (fetch / push)
- **Working Tree** : les fichiers du projet
- **Stashes**, **Submodules**

## Q8–Q9 — Identité
*Window → Preferences → Version Control (Team) → Git → Configuration → User Settings* : le fichier `C:\Users\hp^\.gitconfig` (le même que `git config --global`) contient `user.name = Ghita Jourane`, `user.email = gjourane@gmail.com`, `core.editor = code --wait`. Onglets *Repository Settings* (local) et *System Settings* (system).

## Q10–Q15 — Clone de HelloGitEclipse
Dépôt `HelloGitEclipse` créé sur GitHub (vide), puis *Clone a Git repository → Clone URI* :
- URI : `https://github.com/Ghita20j/HelloGitEclipse.git`
- User : `Ghita20j`, Password : **jeton d'accès personnel** (GitHub n'accepte plus le mot de passe), *Store in Secure Store*
- Destination : `C:\Users\hp^\git\HelloGitEclipse`, remote `origin`

## Q16–Q18 — Projet Java
Projet `HelloGit`, classe `ma.estem.git.HelloGit` avec la méthode `printHello()` ; la console affiche `Hello Git !`.

## Q19
Le projet est dans le workspace : `C:\Users\hp^\eclipse-workspace\HelloGit`, non lié à Git.

## Q20–Q22 — Share Project
Clic droit sur le projet → *Team → Share Project* → dépôt `HelloGitEclipse` → *Finish*.

## Q23–Q25
Le projet est **déplacé** dans `C:\Users\hp^\git\HelloGitEclipse\HelloGit`. L'arborescence affiche `> HelloGit [HelloGitEclipse master]` ; les fichiers portent une icône `?` (non suivis) et `>` signale des changements non commités.

## Q26
Sur GitHub, le dépôt est **toujours vide** : ni commit ni push.

## Q27–Q31 — Commit
*Team → Commit* ouvre la vue **Git Staging** : *Unstaged Changes (6)* (`.classpath`, `.gitignore`, `.project`, `HelloGit.java`, préférences), message « Unborn branch: this commit will create the branch 'master' ».
- Bouton `++` : tous les fichiers passent dans *Staged Changes*.
- Sans message, le commit est **impossible** : le message est obligatoire.
- Message `Ajout de la classe HelloGit` → *Commit* : les icônes `?` et `>` disparaissent.

## Q32–Q36 — Push
*Push HEAD…* → `master → master [new branch]`. Sur GitHub, le dossier `HelloGit` apparaît avec le message du commit à côté des fichiers et dans l'historique.

## Q37–Q38 — TestGit
Nouvelle classe `TestGit` : icône `?` (non suivie), `>` réapparaît sur le projet, et Git Staging affiche *Unstaged Changes (1) : TestGit.java*.
