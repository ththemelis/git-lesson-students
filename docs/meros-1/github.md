# 5. Ανέβασμα στο GitHub

## Δημιουργία repository στο GitHub

1. Συνδεθείτε στο GitHub και πατήστε **+ → New repository**.
2. Βάλτε όνομα `portfolio`.
3. Επιλέξτε **Public**, για να μπορέσουμε αργότερα να δημοσιεύσουμε τη σελίδα δωρεάν.
4. **Μην** προσθέσετε README, .gitignore ή license. Το repository πρέπει να είναι άδειο, αφού έχουμε ήδη ιστορικό στον υπολογιστή.
5. Πατήστε **Create repository**.

## Σύνδεση και πρώτο push

Αντικαταστήστε το `USERNAME` με το δικό σας όνομα χρήστη:

```bash
git remote add origin https://github.com/USERNAME/portfolio.git
git push -u origin main
```

- Το `origin` είναι το όνομα που δίνουμε στο απομακρυσμένο repository.
- Το `-u` συνδέει το τοπικό `main` με το `main` του GitHub. Χρειάζεται μόνο την πρώτη φορά. Από εκεί και πέρα αρκεί `git push`.

## Σύνδεση στον λογαριασμό

=== "Windows"

    Στο πρώτο push ανοίγει παράθυρο σύνδεσης. Πατήστε **Sign in with your browser** και εγκρίνετε. Το Git θυμάται τη σύνδεση για τις επόμενες φορές.

=== "macOS / Linux"

    Εγκαταστήστε το [GitHub CLI](https://cli.github.com/) και πριν από το πρώτο push τρέξτε:

    ```bash
    gh auth login
    ```

    Διαλέξτε **GitHub.com**, μετά **HTTPS**, απαντήστε **Yes** στην ερώτηση για το Git και συνδεθείτε από τον browser.

!!! note "Ο κωδικός του GitHub δεν δουλεύει στο τερματικό"
    Αν το τερματικό σας ζητήσει `Password`, μη γράψετε τον κωδικό του λογαριασμού σας. Το GitHub δεν τον δέχεται εκεί. Ακολουθήστε τα παραπάνω βήματα.

Ανανεώστε τη σελίδα του repository. Τα αρχεία σας είναι εκεί, και στο **Commits** φαίνεται όλο το ιστορικό.

## Η καθημερινή ρουτίνα

```bash
git pull                      # φέρνω ό,τι νέο υπάρχει
# ... δουλεύω ...
git add .
git commit -m "Τι άλλαξα"
git push                      # ανεβάζω
```

## Συνέχεια σε άλλον υπολογιστή

Στο σπίτι δεν ξαναφτιάχνετε το project. Το κατεβάζετε ολόκληρο, μαζί με το ιστορικό:

```bash
git clone https://github.com/USERNAME/portfolio.git
cd portfolio
```

Το `clone` γίνεται μία φορά σε κάθε υπολογιστή. Μετά χρησιμοποιείτε `git pull`.
