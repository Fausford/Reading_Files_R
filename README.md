# Reading Files in R: RStudio, Google Colab, and Posit.cloud

This guide covers how to read data files in **R** across different environments, including:

- **RStudio (Desktop & Server)**

- **Google Colab** (with R kernel)

- **Posit.cloud**

We’ll cover:

- File types (`.csv`, `.xlsx`)

- Reading from local machine

- Reading from a different directory

- Reading from an online source (e.g., GitHub)

---

## 1. File Types and Required Packages

### CSV Files
```r
# Base R
df <- read.csv("mydata.csv")

# Readr package (tidyverse)
library(readr)
df <- read_csv("mydata.csv")

---

### Excel Files

```r
# Install and load readxl
install.packages("readxl")
library(readxl)
df <- read_excel("mydata.xlsx")
---
