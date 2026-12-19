# Kochbuch-Pipeline

## Aufbau (Obsidian-Vault)

- `rezepte/Kochbuch.md`: Inhaltsverzeichnis/Reihenfolge des Buchs (Kapitel per `##`, Rezepte als Obsidian-Wikilinks).
- `rezepte/Rezepte/*.md`: Rezeptdateien (aus dem Obsidian-Vault kopiert).
- `latex/CSMorganaRecipe.cls`: LaTeX-Layout.
- `scripts/kochbuch_builder.py`: Erzeugt einzelne `.tex`-Dateien und das Gesamtkochbuch.
- `build/`: Generierte Dateien und PDF.

## Kapitel und Reihenfolge (`Kochbuch.md`)

Die Reihenfolge und Kapitelstruktur kommen aus `rezepte/Kochbuch.md`. Kapitel sind Überschriften der zweiten Ebene (`##`), Rezepte darunter als Wikilinks:

```markdown
## Nudelgerichte
* [[Fischli Nudeln]]
* [[Thunfisch Zucchini Nudeln]]

## Ofengerichte
* [[Gnocci Auflauf]]
```

- Jedes Kapitel erscheint als eigene Kapitelseite und als Eintrag im Inhaltsverzeichnis; die Rezepte sind darunter eingerückt.
- **Nur Rezepte, die in `Kochbuch.md` stehen, werden ins Buch aufgenommen.** Dateien in `rezepte/Rezepte/`, die nicht verlinkt sind, werden ignoriert (praktisch, wenn der Ordner nur ein Teil eines größeren Vaults ist).
- Einträge in `Kochbuch.md`, zu denen (noch) keine Datei im Rezepte-Ordner existiert, werden mit Hinweis übersprungen.
- Doppelte Einträge werden als Fehler gemeldet.
- `rezepte/Rezepte Planung.md` wird vom Build nicht verwendet.

## Bauen

Im Projektordner ausführen:

```bash
python scripts/kochbuch_builder.py
```

Benötigt Python 3 sowie eine LaTeX-Installation mit `latexmk`, `lualatex` oder `pdflatex`. Das PDF wird unter `build/kochbuch.pdf` erstellt.
