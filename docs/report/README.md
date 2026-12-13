# Sprawozdanie MilesAway

Sprawozdanie projektu zespołowego realizowanego
w roku akademickim 2026/2027.

Dokument jest przygotowywany w systemie LaTeX
i kompilowany do formatu PDF.

## Struktura katalogu

```text
docs/report/
├── main.tex
├── README.md
└── .gitignore
```

## Stan dokumentu

Dokument znajduje się na etapie tworzenia szkieletu.

Rozdziały oznaczone jako planowane będą uzupełniane
wraz z realizacją kolejnych funkcjonalności.

Planowane jest szczegółowe opisanie:

- wdrożenia aplikacji na VPS,
- konfiguracji środowiska produkcyjnego,
- panelu administracyjnego Filament,
- bezpieczeństwa aplikacji,
- testów i odbioru systemu.

## Kompilacja lokalna

### Debian / Ubuntu / WSL

Zainstaluj wymagane pakiety:

```bash
sudo apt-get update
```

```bash
sudo apt-get install -y \
    texlive-latex-base \
    texlive-latex-recommended \
    texlive-fonts-recommended \
    texlive-lang-polish \
    lmodern \
    latexmk
```

Przejdź do katalogu sprawozdania:

```bash
cd docs/report
```

Uruchom kompilację:

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

Wynik:

```text
main.pdf
```

### Windows

Zainstaluj dystrybucję MiKTeX lub TeX Live.

Następnie przejdź do katalogu `docs/report`
i wykonaj dwukrotnie:

```powershell
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

Dwukrotna kompilacja pozwala zaktualizować spis treści
i odwołania wewnętrzne.

### Usuwanie plików pomocniczych

```bash
latexmk -c
```

## Kompilacja w GitHub Actions

Workflow znajduje się w:

```text
.github/workflows/report.yml
```

Kompilacja uruchamiana jest podczas:

- zmian w katalogu docs/report na obsługiwanych gałęziach,
- pull requestów do main obejmujących raport,
- zmian konfiguracji workflow,
- ręcznego uruchomienia workflow.

## Pobieranie PDF

1. Otwórz repozytorium backendu.
2. Przejdź do zakładki Actions.
3. Wybierz LaTeX Report.
4. Otwórz zakończone wykonanie workflow.
5. Przejdź do sekcji Artifacts.
6. Pobierz artefakt MilesAway-Sprawozdanie.

Artefakt jest przechowywany przez 30 dni.

## Zasady aktualizacji

- Aktualizuj raport wraz z implementacją funkcjonalności.
- Oddzielaj funkcje wykonane od planowanych.
- Nie przedstawiaj nieprzeprowadzonych testów jako zaliczonych.
- Nie umieszczaj haseł, tokenów ani kluczy prywatnych.
- Anonimizuj dane widoczne na zrzutach ekranu.
- Podawaj źródła wykorzystanych materiałów.
- Nie commituj plików pomocniczych generowanych przez LaTeX.

Źródłem dokumentu są pliki LaTeX.
PDF jest generowany automatycznie przez GitHub Actions.
