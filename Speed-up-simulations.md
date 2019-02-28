# How to speed up simulation experiments

People often comment "VAST is so slow, how can I conduct a simulation experiment comparing performance with other models?"  It is definitely possible to conduct large, replicated simulation experiments involving VAST (I often do these studies, and others have independently as well), and I use this page to offer a few suggestions for how to speed up simulation experiments.

### Tricks to speed up simulation experiments:

1.  Use more cores -- without any coding changes, you can always install and use Microsoft Open R (MRAN) instead of standard R.  MRAN uses all cores available, and many desktops have 4 cores (resulting in 4-times faster models).  People at AFSC can ask IT for a Virtual Machine (VM) with 10 cores, resulting in 10-times faster models.

2.  Start fixed effects at a good starting point -- VAST by default uses pretty uninformative starting values for fixed and random effects, and then estimation spends a good bit of time improving those.  Many configurations of VAST (i.e., index standardization) are guarunteed to have a quadratic likelihood, so are guaranteed to get to the same MLE regardless of starting values.  During a simulation experiment