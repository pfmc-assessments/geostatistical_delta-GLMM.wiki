# Frequently asked questions

1. How should I decide how many "knots" (`n_x`) to use?

I recommend using relatively fewer knots during model development (e.g., `n_x=250`), and then increasing for a final usage (publication or assessment documents, `n_x=1000`).  Before final usage, I also recommend slightly increasing the number of knots (`n_x=1100`) to confirm that results have stabilized and are not sensitive to small changes in the decision about the number of knots. 