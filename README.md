# Quire for R

<!-- badges: start -->
[![R-universe version](https://damurka.r-universe.dev/quire/badges/version)](https://damurka.r-universe.dev/quire)
[![R CMD check](https://github.com/damurka/quire-r/actions/workflows/R-CMD-check.yml/badge.svg?branch=main)](https://github.com/damurka/quire-r/actions/workflows/R-CMD-check.yml)
[![Documentation](https://github.com/damurka/quire-r/actions/workflows/docs.yml/badge.svg?branch=main)](https://quire-r.damurka.com)
<!-- badges: end -->

quire puts a Word-like report builder in your Shiny app. People drag in your charts and tables, write around them, and download Word, PowerPoint or PDF.

[![The builder in a Shiny app: a ribbon like Word's, the app's charts at the side, and a page with text and a chart](https://quire-r.damurka.com/images/builder.webp)](https://quire-r.damurka.com)

**[Read the documentation](https://quire-r.damurka.com)** · [Build your first app](https://quire-r.damurka.com/articles/start-here/first-app/) · [Functions](https://quire-r.damurka.com/reference/) · [What's new](https://quire-r.damurka.com/changelog/)

## Install

```r
install.packages("quire", repos = c("https://damurka.r-universe.dev", "https://cloud.r-project.org"))
```

See it work, with the example that comes with it:

```r
shiny::runApp(system.file("examples", package = "quire"))
```

## Use

Say which charts you have, and how to draw one. This app also needs ggplot2.

```r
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

[Go through it line by line](https://quire-r.damurka.com/articles/start-here/first-app/), or read [how it works](https://quire-r.damurka.com/articles/start-here/how-it-works/).

## Then add what you need

| To | Read |
|---|---|
| Let people choose a year or region, and edit charts in Word | [Charts and tables](https://quire-r.damurka.com/articles/guides/charts-and-tables/) |
| Keep reports in a folder or a database | [Keep reports](https://quire-r.damurka.com/articles/guides/keep-reports/) |
| Start people off with a report that's already laid out | [Ready-made reports](https://quire-r.damurka.com/articles/guides/ready-made/) |
| Change the language, the colours or the buttons | [Change the builder](https://quire-r.damurka.com/articles/guides/change-the-builder/) |
| Open a report from your app | [Talk to the builder](https://quire-r.damurka.com/articles/guides/talk-to-the-builder/) |
| Have an AI write text from your charts and tables | [Connect an AI](https://quire-r.damurka.com/articles/guides/connect-an-ai/) |
| Make files on a schedule, with no app running | [Write files from R](https://quire-r.damurka.com/articles/guides/files-from-r/) |

## Help

Try [Questions and problems](https://quire-r.damurka.com/articles/help/questions/) first, then [report a problem](https://github.com/damurka/quire-r/issues).

## Licence

quire is free to use in your apps, at work too. Changing it isn't allowed. [Read the licence](LICENSE). The libraries inside it have [their own licences](inst/www/THIRD-PARTY-NOTICES.txt).
