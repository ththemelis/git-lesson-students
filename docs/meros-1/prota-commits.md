# 3. Τα πρώτα commits

## Δημιουργία repository

**Repository** (ή repo) είναι ένας φάκελος που παρακολουθεί το Git.

```bash
mkdir portfolio
cd portfolio
git init
```

Το `git init` δημιουργεί έναν κρυφό φάκελο `.git` με όλο το ιστορικό. Μην τον πειράξετε και μην τον σβήσετε.

## Το πρώτο αρχείο

Ανοίξτε τον φάκελο στο VS Code (**File → Open Folder**) και φτιάξτε το `index.html`:

```html
<!DOCTYPE html>
<html lang="el">
<head>
  <meta charset="utf-8">
  <title>Το portfolio μου</title>
</head>
<body>
  <h1>Μαρία Παπαδοπούλου</h1>
  <p>Σπουδάστρια στη ΣΑΕΚ</p>
</body>
</html>
```

Ρωτήστε το Git τι βλέπει:

```console
$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	index.html

nothing added to commit but untracked files present (use "git add" to track)
```

**Untracked** σημαίνει ότι το Git βλέπει το αρχείο, αλλά δεν το παρακολουθεί ακόμα.

## add και commit

```bash
git add index.html
git commit -m "Προσθήκη αρχικής σελίδας"
```

Τρέξτε ξανά `git status`. Το μήνυμα `nothing to commit, working tree clean` σημαίνει ότι όλα έχουν καταγραφεί.

## Ο κύκλος της δουλειάς

Αλλάξτε την παράγραφο σε `Σπουδάστρια Πληροφορικής στη ΣΑΕΚ` και αποθηκεύστε. Δείτε τι άλλαξε:

```console
$ git diff
-  <p>Σπουδάστρια στη ΣΑΕΚ</p>
+  <p>Σπουδάστρια Πληροφορικής στη ΣΑΕΚ</p>
```

Το `-` δείχνει τι έφυγε και το `+` τι προστέθηκε. (Η πλήρης έξοδος έχει και μερικές γραμμές με πληροφορίες για το αρχείο.) Καταγράψτε την αλλαγή:

```bash
git add index.html
git commit -m "Συμπλήρωση περιγραφής"
```

Αυτός είναι ο κύκλος που θα επαναλαμβάνετε συνεχώς:

```mermaid
flowchart LR
    A[Αλλαγή αρχείων] --> B[git status<br>git diff]
    B --> C[git add]
    C --> D[git commit]
    D --> A
```

!!! tip "Όλα τα αρχεία μαζί"
    Το `git add .` προετοιμάζει όλες τις αλλαγές του φακέλου. Κοιτάξτε πρώτα το `git status`, για να μην προσθέσετε κάτι κατά λάθος.

## Το ιστορικό

```console
$ git log --oneline
9e9804b Συμπλήρωση περιγραφής
3727aab Προσθήκη αρχικής σελίδας
```

Οι χαρακτήρες στην αρχή είναι η ταυτότητα (hash) του commit. Οι δικοί σας θα είναι διαφορετικοί. Το σκέτο `git log` δείχνει και τον συντάκτη και την ημερομηνία. Αν η λίστα γεμίσει την οθόνη, βγείτε με το πλήκτρο `q`.

Για να δείτε τι περιείχε ένα commit:

```bash
git show 9e9804b
```

## Καλά μηνύματα

| Αποφύγετε | Προτιμήστε |
|---|---|
| `allages` | `Προσθήκη φόρμας επικοινωνίας` |
| `fix` | `Διόρθωση συνδέσμου στο μενού` |
| `teliko teliko` | `Αλλαγή χρωμάτων στην αρχική σελίδα` |

Κάντε μικρά και συχνά commits, με μία λογική αλλαγή στο καθένα.

!!! example "Δοκιμάστε το"
    Φτιάξτε ένα `style.css` με περιεχόμενο `h1 { color: teal; }`, συνδέστε το στο `<head>` με `<link rel="stylesheet" href="style.css">` και κάντε ένα commit και για τα δύο αρχεία με μήνυμα `Προσθήκη στυλ`.
