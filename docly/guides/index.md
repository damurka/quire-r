---
title: A report builder for your Shiny app
sidebar_label: Quire for R
description: quire is an R package that puts a Word-like report builder in a Shiny app. People drag in your charts and tables, write, and download Word, PowerPoint or PDF.
---

:::hero Let people write the report **inside your app**
quire puts a Word-like editor in your Shiny app. People add your charts and tables, write around them, and download the file.

:::buttons
- [Build your first app](articles/start-here/first-app.md)
- [See the functions](reference/index.md)
:::

![quire's builder in a Shiny app: a ribbon like Word's, the app's charts at the side, and a page with a heading, text and a chart](/images/builder.webp)
:::

## You draw. quire does the rest.

:::facts
- :icon[chart] **Your charts** Use ggplot2 or anything else. quire asks your app for each one, and your app draws it.
- :icon[pencil] **Their words** Headings, styles, tables, page layout and slide decks, in a ribbon they already know.
- :icon[download] **Real files** Word, PowerPoint and PDF. Charts can stay editable in Word and PowerPoint.
:::

## Start in a minute

:::steps
### Install it
```r
install.packages("quire", repos = c("https://damurka.r-universe.dev", "https://cloud.r-project.org"))
```

### See it work
```r
shiny::runApp(system.file("examples", package = "quire"))
```

### Put it in your app
Say which charts you have, and how to draw one:

```r title="app.R"
library(shiny)
library(quire)

coverage <- data.frame(region = c("North", "Coast", "Lake"), value = c(76, 84, 91))

host <- quire_host(
  kinds = function() list(
    quire_kind("by_region", "chart", "Coverage by region")
  ),
  render = function(request) {
    plot <- ggplot2::ggplot(coverage, ggplot2::aes(region, value)) +
      ggplot2::geom_col()
    quire_plot(plot, request)
  }
)

ui <- fluidPage(quire_ui("reports"))
server <- function(input, output, session) quire_server("reports", host)
shinyApp(ui, server)
```
:::

`kinds` and `render` are all you need. Reports are kept in the reader's browser until you choose a place for them.

[Go through it line by line](articles/start-here/first-app.md)

## Then add what you need

:::cards
- :icon[chart] [Charts and tables](articles/guides/charts-and-tables.md): Let people choose a year or a region, and edit charts in Word.
- :icon[folder] [Keep reports](articles/guides/keep-reports.md): In the browser, a folder or a database.
- :icon[file] [Ready-made reports](articles/guides/ready-made.md): Names and dates that fill themselves in, and your own colours.
- :icon[settings] [Change the builder](articles/guides/change-the-builder.md): Its language and colours, and buttons of your own.
- :icon[code] [Talk to the builder](articles/guides/talk-to-the-builder.md): Open a report from your app, and know what people do.
- :icon[sparkle] [Connect an AI](articles/guides/connect-an-ai.md): It writes the text from your charts and tables.
- :icon[download] [Write files from R](articles/guides/files-from-r.md): Reports that go out by themselves every month.
:::

:::note
quire is free to use in your apps, at work too. Changing it isn't allowed. [Read the license](about/license.md)
:::
