# Warexo-Handbuch

Die öffentliche Dokumentation entsteht aus den RST-Dateien dieses Repositories.

## Lokal erstellen

Mit Python 3.12 oder neuer:

    python -m venv .venv
    .venv/bin/pip install -r requirements.txt
    .venv/bin/sphinx-build -b html -n -W --keep-going . _build/html

Die generierte Startseite ist unter `_build/html/index.html` zu finden.

Vor einem Commit sollten interne Verweise und neue Seiten im strengen
Sphinx-Build ohne Warnungen geprüft werden. Neue Bedienungsanleitungen
orientieren sich am Quellcode und an den tatsächlichen Bezeichnungen der
Warexo-Oberfläche. Der interne Stand der Überarbeitung steht in
`DOKU-PLAN.md`.
