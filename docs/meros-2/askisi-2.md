# Άσκηση 2: Μία σελίδα, δύο άτομα

**Σε ζευγάρια.** Ορίστε ποιος είναι ο **Α** και ποιος ο **Β**. Δουλεύετε στο repository `portfolio` του Α.

## Μέρος Α: Pull requests

1. Ο Α προσκαλεί τον Β ως συνεργάτη. Ο Β δέχεται και κάνει `git clone`.
2. Ο Α ανοίγει δύο issues: «Σελίδα χόμπι» και «Σελίδα συνδέσμων».
3. Ο καθένας αναλαμβάνει ένα issue και δουλεύει σε δικό του branch:
    - Ο Α φτιάχνει το `hobby.html` στο branch `hobby`.
    - Ο Β φτιάχνει το `links.html` στο branch `links`.
4. Ο καθένας ανεβάζει το branch του και ανοίγει pull request που κλείνει το issue του (`Closes #...`).
5. Ο καθένας διαβάζει το pull request του άλλου, γράφει ένα σχόλιο και κάνει το merge.
6. Και οι δύο: `git switch main` και `git pull`.

## Μέρος Β: Conflict

7. Ο καθένας φτιάχνει νέο branch (`titlos-a` και `titlos-b`) και αλλάζει **την ίδια γραμμή** `<h1>` στο `index.html`.
8. Ανεβάζετε και οι δύο και ανοίγετε pull requests. Κάντε merge το pull request του Α.
9. Το GitHub γράφει τώρα ότι το pull request του Β έχει conflicts. Ο Β τα λύνει στον υπολογιστή του:

    ```bash
    git switch main
    git pull
    git switch titlos-b
    git merge main
    # διορθώνω το index.html
    git add index.html
    git commit --no-edit
    git push
    ```

10. Κάντε merge και το δεύτερο pull request.

## Μέρος Γ: Δημοσίευση

11. Προσθέστε `README.md` με τα ονόματά σας, μέσα από pull request.
12. Ο Α ενεργοποιεί το GitHub Pages.

## Παραδοτέο

Ο σύνδεσμος του repository και ο σύνδεσμος της δημοσιευμένης σελίδας.

- [ ] Υπάρχουν τουλάχιστον 5 pull requests που έγιναν merge.
- [ ] Έχουν κάνει commits και τα δύο μέλη.
- [ ] Στο `index.html` δεν έχουν μείνει σύμβολα `<<<<<<<`, `=======` ή `>>>>>>>`.

## Ερωτήσεις επανάληψης

??? question "Σε ποιο branch πρέπει να βρίσκομαι όταν τρέχω `git merge contact`;"
    Σε αυτό που θα δεχτεί τις αλλαγές, συνήθως στο `main`.

??? question "Τι διαφορά έχει το merge στο τερματικό από το pull request;"
    Το αποτέλεσμα είναι το ίδιο. Το pull request προσθέτει συζήτηση και έλεγχο πριν από την ένωση.

??? question "Στο Μέρος Β, γιατί ο Β ενώνει το `main` στο branch του και όχι το αντίθετο;"
    Για να λύσει το conflict στο δικό του branch, χωρίς να πειράξει το `main`. Μετά το pull request ενώνεται κανονικά.
