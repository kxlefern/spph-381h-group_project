# Reproducibility Note

To reproduce our outputs, open the repository in a new codespace and from the project root, run `quarto render report/report.qmd` and `quarto render dashboard/dashboard.qmd`. Both sources load the committed CSV at `data/13100835.csv` using a relative path and require only `tidyverse` and `knitr`. 