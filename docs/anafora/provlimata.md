# Συχνά προβλήματα

Ξεκινήστε πάντα με `git status`.

??? failure "`fatal: not a git repository`"
    Δεν βρίσκεστε μέσα στον φάκελο του project. Δείτε πού είστε με `pwd` και πηγαίνετε στον σωστό φάκελο με `cd`.

??? failure "`Author identity unknown` ή `Please tell me who you are`"
    Δεν έχετε ορίσει όνομα και email. Δείτε την [πρώτη ρύθμιση](../meros-1/egkatastasi.md#πρώτη-ρύθμιση).

??? failure "`nothing to commit, working tree clean`"
    Δεν υπάρχει κάτι νέο. Μήπως δεν αποθηκεύσατε το αρχείο στον επεξεργαστή;

??? failure "`error: src refspec main does not match any`"
    Δεν έχετε κάνει ακόμα commit ή το branch σας λέγεται `master`. Κάντε ένα commit, δείτε το όνομα με `git branch` και, αν χρειάζεται, μετονομάστε το με `git branch -M main`.

??? failure "`error: remote origin already exists`"
    Υπάρχει ήδη σύνδεση. Αλλάξτε τη διεύθυνση με `git remote set-url origin <url>`.

??? failure "`! [rejected] main -> main (fetch first)`"
    Στο GitHub υπάρχουν commits που δεν έχετε. Κάντε `git pull` και μετά `git push`.

??? failure "`fatal: refusing to merge unrelated histories`"
    Φτιάξατε το repository στο GitHub με README, ενώ είχατε ήδη ιστορικό στον υπολογιστή. Τρέξτε μία φορά `git pull origin main --allow-unrelated-histories` και μετά `git push`.

??? failure "`Authentication failed` ή `Permission denied` (403)"
    Είστε συνδεδεμένοι με άλλον λογαριασμό ή δεν έχετε δεχτεί την πρόσκληση του συνεργάτη. Σε κοινόχρηστο υπολογιστή σβήστε τα [αποθηκευμένα στοιχεία](../meros-1/egkatastasi.md#αν-ο-υπολογιστής-είναι-κοινόχρηστος) και δοκιμάστε ξανά.

??? failure "Έκανα commit στο `main` αντί για νέο branch"
    Αν δεν έχετε κάνει push, φτιάξτε το branch εκεί που είστε με `git switch -c neo-branch`. Το commit υπάρχει πλέον και σε αυτό. Μετά επαναφέρετε το `main` στην κατάσταση του GitHub με `git branch -f main origin/main`.

??? failure "Το αρχείο είναι πολύ μεγάλο για το GitHub"
    Το GitHub απορρίπτει αρχεία πάνω από 100 MB. Αν το αρχείο μπήκε στο τελευταίο commit και δεν έχετε κάνει push, τρέξτε `git rm --cached arxeio` και `git commit --amend --no-edit`. Μετά προσθέστε το στο `.gitignore`.

??? failure "`warning: LF will be replaced by CRLF`"
    Εμφανίζεται στα Windows και αφορά τον τρόπο που αποθηκεύεται η αλλαγή γραμμής. Μπορείτε να το αγνοήσετε.

??? failure "Το τερματικό κόλλησε και δείχνει `:` ή `(END)`"
    Βλέπετε μια μεγάλη λίστα. Πατήστε `q` για έξοδο.
