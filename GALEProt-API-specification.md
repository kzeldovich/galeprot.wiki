GALEProt API defines a C-struct `GALE_Data` that contains all parameters and pointers required for API functioning. All of the API functions requires pointer to `GALE_Data` strcut as a first argument, except for `galeprot_init` and `galeprot_close` functions, which require pointer to pointer to `GALE_Data` strcut.

### `galeprot_init(GALE_Data **gd)`
This function intitalizes the GALEProt library and must be called one time before any GALEProt calls. This function allocates the `gd` struct instance and checks if there is a compatible nvidia GPU available.

### `galeprot_load_forcefield(GALE_Data *gd, const char *fname)`
This function loads a matrix of pairwise interaction energies between 20 amino acid types. Most common example of such a force field is the [MJ96 matrix](http://www.sciencedirect.com/science/article/pii/S002228369690114X). Second argument of the function is the file name with the matrix, which must be in a three-column format: `C L -2.33`

`int f=0`