# How to add new covariates:

### Does your variable affect the density of the species, or increase/decrease the proportion of fish that are caught within a given arae?
* If it affects density, then it is a "spatial variable"
* If it increases/decreases the proportion of fish caught within the area swept, then its a "catchability variable" 
* See [Glossary](https://github.com/nwfsc-assess/geostatistical_delta-GLMM/wiki/glossary) for more details

### If its a "catchability variable", then adding it is easy!
* Just change Q_ik in the input to Data_Fn()
* Q_ik should have rows equal to the number of observation, and columns equal to the number of catchability variables that you want to include
* For example, if you have a data set with two gears (and data to estimate the ratio of catchability between the two), then Q_ik should be a design matrix have 1 column, with 0 for the reference gear, and 1 for the different gear.  It can be calculated by using the function vector_to_design_matrix(), but removing one of the columns.  