# 7. Conflicts

**Conflict** έχουμε όταν δύο branches άλλαξαν τις ίδιες γραμμές και το Git δεν ξέρει ποια εκδοχή να κρατήσει. Δεν είναι σφάλμα και δεν χάλασε κάτι. Απλώς πρέπει να αποφασίσετε εσείς.

## Προκαλούμε ένα conflict

Στο branch `dark` αλλάξτε το `style.css` σε `h1 { color: navy; }`:

```bash
git switch -c dark
# αλλάζω το χρώμα σε navy και αποθηκεύω
git add style.css
git commit -m "Σκούρο μπλε χρώμα τίτλου"
```

Στο `main` αλλάξτε την **ίδια γραμμή** σε `h1 { color: crimson; }`:

```bash
git switch main
# αλλάζω το χρώμα σε crimson και αποθηκεύω
git add style.css
git commit -m "Κόκκινο χρώμα τίτλου"
```

Ενώστε τα:

```console
$ git merge dark
Auto-merging style.css
CONFLICT (content): Merge conflict in style.css
Automatic merge failed; fix conflicts and then commit the result.
```

## Το λύνουμε

Ανοίξτε το `style.css`. Το Git έγραψε και τις δύο εκδοχές:

```text
<<<<<<< HEAD
h1 { color: crimson; }
=======
h1 { color: navy; }
>>>>>>> dark
```

- Ανάμεσα στο `<<<<<<< HEAD` και το `=======` είναι η εκδοχή του branch όπου βρίσκεστε (`main`).
- Ανάμεσα στο `=======` και το `>>>>>>> dark` είναι η εκδοχή που έρχεται.

Κάντε τρία πράγματα:

1. **Επεξεργαστείτε** το αρχείο ώστε να μείνει μόνο ό,τι θέλετε. Σβήστε και τις τρεις γραμμές με τα σύμβολα:

    ```css
    h1 { color: navy; }
    ```

2. **Δηλώστε** ότι λύθηκε: `git add style.css`
3. **Ολοκληρώστε** το merge: `git commit --no-edit`

Το `--no-edit` κρατά το έτοιμο μήνυμα `Merge branch 'dark'`. Τέλος:

```bash
git branch -d dark
git push
```

!!! tip "Με κουμπιά στο VS Code"
    Πάνω από κάθε conflict το VS Code δείχνει τις επιλογές **Accept Current Change**, **Accept Incoming Change** και **Accept Both Changes**. Μετά χρειάζονται πάλι `git add` και `git commit`.

!!! success "Μετάνιωσα"
    Πριν ολοκληρώσετε το merge, το `git merge --abort` σας γυρίζει ακριβώς εκεί που ήσασταν.

## Πώς τα αποφεύγουμε

- Κάντε `git pull` πριν ξεκινήσετε δουλειά.
- Κρατήστε τα branches μικρά και σύντομα.
- Συνεννοηθείτε ποιος δουλεύει σε ποιο αρχείο.
