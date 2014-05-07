GALEProt API defines a C-struct `GALE_Data` that contains all parameters and pointers required for API functioning. All of the API functions requires pointer to `GALE_Data` strcut as a first argument, except for `galeprot_init` and `galeprot_close` functions, which require pointer to pointer to `GALE_Data` strcut.

### `galeprot_init(GALE_Data **gd)`
This function intitalizes the GALEProt library and must be called one time before any GALEProt calls. This function allocates the `gd` struct instance and checks if there is a compatible nvidia GPU available.

### `galeprot_load_forcefield(GALE_Data *gd, const char *fname)`
This function loads a matrix of pairwise interaction energies between 20 amino acid types ([MJ96 matrix](http://www.sciencedirect.com/science/article/pii/S002228369690114X) for example). Second argument of the function is the file name with the matrix (force field). The following 3 column file format is expected `C L -2.33\n`: first 2 entries are space separated amino acid types, and the 3rd one is the energy of a given pair. The force field must be symmetric, so that  `C L` and `L C` pairs have the same interaction energy. There must be 190 <= rows <= 400 in the file covering all possible amino acid pairs. This function allocates and copies device force field array.

### `galeprot_load_contactmap(GALE_Data *gd, const char *fname)`
This function loads contact maps for all protein conformations from the file `fname`. 3 column format of the file is expected `0 16 26`: first entry is the conformation index, 2 latter entries are the indexes of contacting residues in the protein sequence (zero based numbering is assumed for residues in sequences). All entries for a given protein structure must be uninterrupted in the file, and zero based consecutive numbering of the protein conformations is expected as well. This function analyses loaded conformational space and translates contact maps into a compressed format that is used later on for computations on the GPU. 




























