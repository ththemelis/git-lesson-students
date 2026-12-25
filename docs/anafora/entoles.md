# Οι εντολές με μια ματιά

## Αρχή

| Εντολή | Τι κάνει |
|---|---|
| `git init` | Ξεκινά repository στον τρέχοντα φάκελο |
| `git clone <url>` | Κατεβάζει ένα υπάρχον repository |
| `git config --global --list` | Δείχνει τις ρυθμίσεις σας |

## Καθημερινά

| Εντολή | Τι κάνει |
|---|---|
| `git status` | Δείχνει πού βρίσκεστε και τι άλλαξε |
| `git diff` | Δείχνει τις αλλαγές που δεν έγιναν `add` |
| `git diff --staged` | Δείχνει τις αλλαγές που θα μπουν στο commit |
| `git add <αρχείο>` / `git add .` | Προετοιμάζει ένα αρχείο ή όλα |
| `git commit -m "μήνυμα"` | Καταγράφει τις αλλαγές |
| `git log --oneline --graph` | Δείχνει το ιστορικό |

## Αναίρεση

| Εντολή | Τι κάνει |
|---|---|
| `git restore <αρχείο>` | Πετά τις αλλαγές του αρχείου |
| `git restore --staged <αρχείο>` | Αναιρεί το `add` |
| `git commit --amend -m "μήνυμα"` | Διορθώνει το τελευταίο commit, πριν από το push |
| `git revert <hash>` | Ακυρώνει ένα commit με νέο commit |
| `git stash` / `git stash pop` | Κρύβει και επαναφέρει αλλαγές |

## Branches

| Εντολή | Τι κάνει |
|---|---|
| `git branch` | Δείχνει τα branches |
| `git switch -c <όνομα>` | Φτιάχνει branch και μεταφέρεται σε αυτό |
| `git switch <όνομα>` | Αλλάζει branch |
| `git merge <όνομα>` | Ενώνει το branch στο τρέχον |
| `git merge --abort` | Ακυρώνει ένα merge με conflicts |
| `git branch -d <όνομα>` | Σβήνει branch που έχει ενωθεί |

## GitHub

| Εντολή | Τι κάνει |
|---|---|
| `git remote add origin <url>` | Συνδέει το repository με το GitHub |
| `git remote -v` | Δείχνει με ποια διεύθυνση συνδέεται |
| `git push -u origin <branch>` | Ανεβάζει branch για πρώτη φορά |
| `git push` | Ανεβάζει τα νέα commits |
| `git pull` | Κατεβάζει και ενώνει τα νέα commits |
| `git fetch` | Κατεβάζει χωρίς να ενώνει |
