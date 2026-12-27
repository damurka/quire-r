# quire 0.2.18

**AI**

* `report.suggest` puts an AI's changes on the page, and people keep or undo each one.
* `report.stream.open` shows a text while the AI writes it.
* `report.pending` marks the blocks that the AI will write next.
* [Connect an AI](https://quire-r.damurka.com/articles/connect-an-ai.html) shows how to use them.

**The builder**

* `quire_ui("reports", open = "review")` opens a report when the page loads.
* People can search and sort their reports.
* New ruler, and a menu for downloads.

# quire 0.2.17

* Data tables have **Align numbers** and **Align text**: left, centre, right or as drawn. Word, PowerPoint and print follow them.

# quire 0.2.16

* `quire_to_pdf()`, `quire_html_pdf()` and `quire_print_pages()` make PDF files.
* `quire_theme_from_file()` reads the theme of an Office file.
* `quire_chart_options()` gives the options of charts.
* A table that R drew can become one that people edit.
* The chart settings have three tabs, with every fill and border.
* New print preview.

# quire 0.2.5

* **Wrap Text** and **Position** work as they do in Word.
* Tables can be resized in both directions.
* Fixed: content could run past the end of a page.

# quire 0.2.4

* New: **Write this section** asks an AI for a section.
* The settings of a chart are in the Format pane.
* Tables can be moved.
* Fixed: pages could shake while you type.

# quire 0.2.3

* Fixed: readers lost their place when an AI changed the open report.

# quire 0.2.2

* Tables from R keep their formatting, and continue on the next page.

# quire 0.2.1

* Fixed: Word couldn't open files with several pictures.

# quire 0.2.0

* New: `quire_export()` writes files from R.

# quire 0.1.0

First version: Quire's report builder in Shiny apps.
