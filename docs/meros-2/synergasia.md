# 8. Συνεργασία στο GitHub

Η Μαρία έχει το repository και ο Νίκος θέλει να βοηθήσει. Κανείς δεν γράφει κατευθείαν στο `main`. Κάθε αλλαγή γίνεται σε branch και περνά από **pull request** (PR), δηλαδή μια πρόταση αλλαγής που ο άλλος διαβάζει πριν ενωθεί.

```mermaid
flowchart LR
    A[git pull] --> B[Νέο branch]
    B --> C[Commits]
    C --> D[git push]
    D --> E[Pull request]
    E --> F[Έλεγχος]
    F --> G[Merge]
    G --> A
```

## Πρόσκληση συνεργάτη

Η Μαρία ανοίγει στο repository **Settings → Collaborators → Add people** και γράφει το username του Νίκου. Ο Νίκος δέχεται την πρόσκληση από το email του ή από τις ειδοποιήσεις του GitHub και κατεβάζει το project:

```bash
git clone https://github.com/USERNAME/portfolio.git
cd portfolio
```

## Από το branch στο pull request

**1. Ο Νίκος δουλεύει σε δικό του branch και το ανεβάζει:**

```bash
git switch -c about
# φτιάχνει το about.html
git add about.html
git commit -m "Προσθήκη σελίδας about"
git push -u origin about
```

**2. Ανοίγει το pull request.** Στη σελίδα του repository εμφανίζεται το κουμπί **Compare & pull request**. Γράφει τι άλλαξε και γιατί και πατά **Create pull request**.

**3. Η Μαρία το ελέγχει.** Στην καρτέλα με τα αλλαγμένα αρχεία (**Files changed**) διαβάζει τον κώδικα, αφήνει σχόλια σε γραμμές και εγκρίνει ή ζητά αλλαγές. Αν χρειαστούν διορθώσεις, ο Νίκος κάνει νέα commits στο ίδιο branch και `git push`. Το pull request ενημερώνεται μόνο του.

**4. Ενώνουν.** Πατούν **Merge pull request** και μετά **Delete branch**.

**5. Και οι δύο ενημερώνουν τον υπολογιστή τους:**

```bash
git switch main
git pull
```

Ο Νίκος σβήνει και το τοπικό του branch με `git branch -d about`.

!!! warning "Το βήμα που ξεχνιέται"
    Μετά από κάθε merge στο GitHub κάντε `git switch main` και `git pull`. Αλλιώς το επόμενο branch σας θα ξεκινήσει από παλιό κώδικα.

## Όταν το push απορρίπτεται

```console
$ git push
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/USERNAME/portfolio.git'
```

Κάποιος ανέβασε αλλαγές που δεν έχετε. Κατεβάστε τες και ξαναδοκιμάστε:

```bash
git pull
git push
```

Αν το `pull` φέρει conflict, το λύνετε [όπως μάθαμε](conflicts.md). Μη χρησιμοποιήσετε `git push --force`: σβήνει τη δουλειά του άλλου.

!!! info "fetch και pull"
    Το `git fetch` κατεβάζει τα νέα χωρίς να πειράξει τα αρχεία σας. Το `git pull` είναι `fetch` και αμέσως μετά `merge`.

## Issues

Στην καρτέλα **Issues** γράφετε εργασίες και προβλήματα, για παράδειγμα «Το μενού δεν φαίνεται στο κινητό». Αν στην περιγραφή του pull request γράψετε `Closes #3`, το issue 3 κλείνει αυτόματα μόλις γίνει το merge στο `main`.

## Και αν δεν είμαι συνεργάτης;

Για project άλλων πατάτε **Fork**. Δημιουργείται ένα αντίγραφο στον δικό σας λογαριασμό, δουλεύετε εκεί και στέλνετε pull request προς το αρχικό. Έτσι λειτουργεί το λογισμικό ανοιχτού κώδικα.
