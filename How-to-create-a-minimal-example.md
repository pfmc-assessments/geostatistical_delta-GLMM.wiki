If you'd like a package author to explore your code, we request that you provide a "minimal example". Most times, a minimal example involves:

1.  Running your personal code up until right before you would call `Data_Fn`, while reducing the number of knots and/or data so that it can be run easily on a laptop (<2 GB memory)
2.  Save your global variables (i.e., the objects in your R terminal at that point) using `save.image`
3.  Create a new R script that loads the `save.image` object using `load.image`, runs `Data_Fn`, `Buil_TMB_Fun`, and `TMBhelper::Optimize`, and any plotting function you would like help with.
4.  Confirm that this R script re-creates your problem in a new R terminal
5.  Send the R script and your `save.image` object to the package author.