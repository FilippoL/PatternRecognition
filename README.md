# PatternRecognition

Handwritten digit recognition on MNIST in R, as a practical assignment for a Pattern Recognition course (November to December 2019).

It explores the pixel data, discards constant pixels, builds simple features (density, edge detection, principal components) and compares multinomial logistic regression, a neural network and an SVM, including a McNemar test.

Status: finished assignment.

## Stack

R and R Markdown: OpenImageR, dplyr, nnet, glmnet, e1071, factoextra, ggplot2, caret, reshape2, gridExtra.

## Running

Not verified. Open `project_pattern_recognition.Rproj` in RStudio, install the packages listed at the top of `assignment_combined.Rmd`, then run or knit that file. It reads `mnist.csv`. Set `production = FALSE` in the setup chunk for a quicker run on a smaller sample.

## Layout

| Path | Content |
|---|---|
| `assignment_combined.Rmd` | full analysis |
| `assignment.tex`, `assignment.html` | report |
| `figures/` | plots used in the report |
| `tuned_*.rds` | saved tuned models |
| `*.ipynb` | notebooks |

## Credits

Team project: Olusanmi Hundogan and Filippo Libardi. No licence has been chosen.
