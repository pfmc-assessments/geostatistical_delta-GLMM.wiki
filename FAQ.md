# Frequently asked questions

1. How should I decide how many "knots" (`n_x`) to use?

I recommend using relatively fewer knots during model development (e.g., `n_x=250`), and then increasing for a final usage (publication or assessment documents, `n_x=1000`).  Before final usage, I also recommend slightly increasing the number of knots (`n_x=1100`) to confirm that results have stabilized and are not sensitive to small changes in the decision about the number of knots. 

1. What are the definitions for encounter probability and positive catch rates?

`SpatialDeltaGLMM` implements a delta-model.  Delta-models are used to analyze catch data in units biomass, where the response (biomass) is always either continuous and positive valued (weight of a species in a given sample), or zero (the species is not encountered in that sample).  Encounter probability is the predicted probability of encountering the species, while positive catch rate is the expected catch in weight for that sample if the species is encountered.  Encounter probability are typically each modeled independently using a generalized linear mixed model.  The product of encounter probability and positive catch rate is therefore the expected catch in weight for a given sample, and is equal to local density times local catchability.  