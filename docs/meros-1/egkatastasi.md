# 2. Εγκατάσταση και ρύθμιση

## Εγκατάσταση

=== "Windows"

    Κατεβάστε το Git από το [git-scm.com](https://git-scm.com/downloads) και εγκαταστήστε το με τις προεπιλογές. Μαζί εγκαθίσταται το **Git Bash**, το τερματικό που θα χρησιμοποιούμε.

=== "macOS"

    Ανοίξτε το Terminal και τρέξτε:

    ```bash
    xcode-select --install
    ```

=== "Linux (Debian/Ubuntu)"

    ```bash
    sudo apt install git
    ```

Εγκαταστήστε και το [VS Code](https://code.visualstudio.com/) για να γράφετε τα αρχεία σας. Ελέγξτε ότι το Git δουλεύει:

```bash
git --version
```

Για το μάθημα αρκεί οποιαδήποτε έκδοση από την 2.28 και πάνω.

## Λίγες εντολές τερματικού

| Εντολή | Τι κάνει |
|---|---|
| `pwd` | Δείχνει σε ποιον φάκελο βρίσκεστε |
| `ls` | Δείχνει τα αρχεία του φακέλου |
| `cd fakelos` | Μπαίνει σε έναν φάκελο |
| `cd ..` | Πηγαίνει έναν φάκελο πίσω |
| `mkdir fakelos` | Δημιουργεί φάκελο |

Στα Windows μπορείτε να κάνετε δεξί κλικ σε έναν φάκελο και να διαλέξετε **Open Git Bash here**. Στα Windows 11 ίσως χρειαστεί πρώτα το **Show more options**.

## Πρώτη ρύθμιση

Το Git γράφει το όνομα και το email σας σε κάθε commit. Βάλτε το email του λογαριασμού σας στο GitHub:

```bash
git config --global user.name "Maria Papadopoulou"
git config --global user.email "maria@example.com"
```

Δύο ακόμα ρυθμίσεις, για να έχουμε όλοι την ίδια συμπεριφορά:

```bash
git config --global init.defaultBranch main
git config --global pull.rebase false
```

Η πρώτη ονομάζει `main` το αρχικό branch, όπως στο GitHub. Η δεύτερη ορίζει τι κάνει το `git pull` όταν έχουν γίνει αλλαγές και στις δύο πλευρές. Δείτε το αποτέλεσμα:

```bash
git config --global --list
```

!!! info "Το email σας θα είναι δημόσιο"
    Σε δημόσιο repository όλοι βλέπουν το email των commits. Αν δεν το θέλετε, ανοίξτε στο GitHub **Settings → Emails**, ενεργοποιήστε το **Keep my email addresses private** και βάλτε στο `user.email` τη διεύθυνση `...@users.noreply.github.com` που σας δίνει.

## Αν ο υπολογιστής είναι κοινόχρηστος

Στο εργαστήριο το ίδιο PC το χρησιμοποιούν κι άλλοι. Πριν φύγετε:

1. Κάντε `git push`, για να μη μείνει δουλειά μόνο εκεί.
2. Αποσυνδεθείτε από το GitHub στον browser.
3. Σβήστε τα αποθηκευμένα στοιχεία. Στα Windows ανοίξτε το **Credential Manager → Windows Credentials** και αφαιρέστε την εγγραφή `git:https://github.com`.
4. Σβήστε το όνομα και το email σας:

    ```bash
    git config --global --unset user.name
    git config --global --unset user.email
    ```
