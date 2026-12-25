# 6. Branches και merge

## Γιατί branches

Ένα **branch** είναι μια παράλληλη γραμμή ανάπτυξης. Δοκιμάζετε κάτι νέο χωρίς να επηρεάζετε το `main`, που πρέπει να δουλεύει πάντα. Αν πετύχει, το ενώνετε. Αν όχι, το σβήνετε.

```mermaid
%%{init: {'themeVariables': {'git0': '#2a9d8f', 'git1': '#e8764f', 'gitBranchLabel0': '#ffffff', 'gitBranchLabel1': '#ffffff', 'commitLabelColor': '#212121', 'commitLabelBackground': '#eeeeee'}}}%%
gitGraph
    commit id: "Αρχική σελίδα"
    commit id: "Στυλ"
    branch contact
    commit id: "Φόρμα"
    commit id: "Διόρθωση φόρμας"
    checkout main
    commit id: "Νέος τίτλος"
    merge contact id: "Merge"
```

## Δημιουργία branch

```bash
git switch -c contact
```

Το `-c` δημιουργεί το branch και σας μεταφέρει σε αυτό. Φτιάξτε μια σελίδα `contact.html` με περιεχόμενο `<h1>Επικοινωνία</h1>` και καταγράψτε την:

```bash
git add contact.html
git commit -m "Προσθήκη σελίδας επικοινωνίας"
```

Δείτε τα branches σας. Ο αστερίσκος δείχνει πού βρίσκεστε:

```console
$ git branch
* contact
  main
```

## Εναλλαγή

```bash
git switch main
```

Κοιτάξτε τον φάκελο: το `contact.html` εξαφανίστηκε. Δεν χάθηκε, υπάρχει στο branch `contact`. Το Git αλλάζει τα αρχεία του φακέλου ανάλογα με το branch.

!!! tip "Κάντε commit πριν αλλάξετε branch"
    Αν έχετε μισοτελειωμένη δουλειά που δεν θέλετε να κάνετε commit, το `git stash` την κρύβει προσωρινά και το `git stash pop` την επαναφέρει.

## Ένωση (merge)

Πρώτα πηγαίνετε στο branch που θα **δεχτεί** τις αλλαγές και μετά ενώνετε το άλλο:

```console
$ git switch main
$ git merge contact
Updating a380284..d0eb470
Fast-forward
 contact.html | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 contact.html
```

**Fast-forward** σημαίνει ότι το `main` δεν είχε αλλάξει στο μεταξύ, οπότε απλώς προχώρησε μπροστά. Αν είχαν αλλάξει και τα δύο, το Git θα έφτιαχνε ένα **merge commit**. Τότε ανοίγει ο επεξεργαστής κειμένου για το μήνυμα.

!!! note "Αν βρεθείτε στον επεξεργαστή Vim"
    Πατήστε `Esc`, γράψτε `:wq` και πατήστε `Enter`. Για να ανοίγει το VS Code αντί για το Vim: `git config --global core.editor "code --wait"`.

Το branch έκανε τη δουλειά του, οπότε το σβήνετε και ανεβάζετε το `main`:

```bash
git branch -d contact
git push
```

Για να βλέπετε το ιστορικό ως γράφημα:

```bash
git log --oneline --graph --all
```

!!! info "switch και checkout"
    Σε παλιότερους οδηγούς θα δείτε `git checkout contact` και `git checkout -b contact`. Κάνουν το ίδιο με τα `git switch contact` και `git switch -c contact`.
