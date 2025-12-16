#my-first-R-package
x <- "Trinh, Trung, Tram"

strsplit(x, split = ",") #base R
[[1]]
[1] ""Trinh"    "Trung"   "Tram"

stringr:: str_split(x, pattern = ",")

[[1]]
[1] ""Trinh"    "Trung"   "Tram"

Both outputs are lists. However, I wanted the outputs be character vectors.

Let's write a function that does this job!