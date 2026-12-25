# Μάθημα Git και GitHub

Εισαγωγικό μάθημα δύο τρίωρων για σπουδαστές ΣΑΕΚ, φτιαγμένο με [MkDocs](https://www.mkdocs.org/) και το θέμα Material.

Οι σελίδες του μαθήματος βρίσκονται στον φάκελο `docs/`. Ξεκινήστε από το [docs/index.md](docs/index.md).

## Τοπική προβολή

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Windows (PowerShell):

```powershell
py -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m mkdocs serve
```

Το site ανοίγει στο <http://127.0.0.1:8000>.

## Δημοσίευση στο GitHub Pages

Αφού ανεβάσετε τον φάκελο σε repository στο GitHub:

```bash
mkdocs gh-deploy
```

Η εντολή χτίζει το site και το ανεβάζει στο branch `gh-pages`. Την πρώτη φορά ελέγξτε ότι στο **Settings → Pages** είναι επιλεγμένο το branch `gh-pages`.
