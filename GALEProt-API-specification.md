GALEProt API defines a C-struct `GALE_Data` that contains all parameters and pointers required for API functioning. All of the API functions requires pointer to `GALE_Data` strcut as a first argument, except for `galeprot_init` and `galeprot_close` functions, which require pointer to pointer to `GALE_Data` strcut.

##### `void galeprot_init(GALE_Data **gd)`
This function intitalizes the GALEProt library and must be called one time before any GALEProt calls. This function allocates the `gd` struct instance and checks if there is a compatible nvidia GPU available.

##### `void galeprot_load_forcefield(GALE_Data *gd, const char *fname)`
This function loads a matrix of pairwise interaction energies between 20 amino acid types ([MJ96 matrix](http://www.sciencedirect.com/science/article/pii/S002228369690114X) for example). Second argument of the function is the file name with the matrix (force field). The following 3 column file format is expected:
  
     C L -2.33
     I R -1.50
     ...
  
first 2 entries are space separated amino acid types, and the 3rd one is the energy of a given pair. The force field must be symmetric, so that  `C L` and `L C` pairs have the same interaction energy. There must be 190 <= rows <= 400 in the file covering all possible amino acid pairs. This function does force field host and device memory allocations and copying. Beware that this function does not check is the provided force field makes sense, so it is user's responsibility to ensure it is the case.

##### `void galeprot_load_contactmap(GALE_Data *gd, const char *fname, int num_conf)`
This function loads [contact maps](http://en.wikipedia.org/wiki/Protein_contact_map) for `num_conf` [lattice protein](http://en.wikipedia.org/wiki/Lattice_protein) conformations from the file `fname`. 3 column format of the file is expected:

    0 16 26
    0 3 18
    ...

first entry is the conformation index, 2 latter entries are the indexes of contacting residues in the protein sequence (zero based numbering is assumed for residues in sequences). All entries for a given protein structure must go uninterrupted in the file, and zero based consecutive numbering of the protein conformations is expected (structure with indexes `0` to  `num_conf-1` are read, structures with greater indexes are neglected). This function analyses loaded conformational space and translates contact maps into a compressed format that is used later on for lattice protein folding on the GPU. This function does all necessary host and device memory allocations and copying.

##### `void galeprot_load_bind_faces(GALE_Data *gd, const char *fname, int num_conf, int edge_len)`
This function loads surface residue indexes for a given set of protein structures, grouped by location on a face of a cube representing given lattice protein structure. Name of the file with surface residues expected as the 2nd argument `fname`. This function reads surface residues for `num_conf` conformations. Function expects following file format:

    0 0 3 15 26 7 ... 11
    0 1 0 9 23 0 4 ... 10
    ...

1st entry here is the lattice protein structure index ranging from 0 to `num_conf -1` (one to one correspondence with indexes in the contact maps is expected, but it is user who must ensure that this is the case), 2nd one is the index of the face of the cube (there are 6 faces and indexes range from 0 to 5), 3rd one is the index of the orientation of a given face (4 orientations and index ranging from 0 to 3), then `edge_len*edge_len` of residue indexes are expected on the same row, where `edge_len` is the number of residues residing on the cube's edge. `edge_len` is provided explicitly as the 4th function argument and it can be 3, 4 or 5, corresponding to the 3*3*3 , 4*4*4 and 5*5*5 cubic lattices. In total there are 24 rows expected per each protein structure as there are 6 faces by 4 orientations each. This function does all necessary host and device memory allocations and copying.

##### `void galeprot_set_fold_worksize(GALE_Data *gd, int fold_worksize)`
This function sets the size of the chunk of the sequences being processed on the GPU at the same time. Due to memory and some other limitations number of protein sequences that can be folded on GPU at the same time is limited, thereby we split total amount of sequences into chunks of `fold_worksize` size to be processed sequentially. It is user's responsibility to ensure that a given `fold_worksize` is compatible with the available hardware (see examples for recommendations). 

##### `void galeprot_set_bind_worksize(GALE_Data *gd, int bind_worksize)`
This function sets the size of the chunk of the sequence pairs being processed on the GPU at the same time. Due to memory and some other limitations number of protein sequences that can be bound on GPU at the same time is limited, thereby we split total amount of sequence pairs into chunks of `bind_worksize` size to be processed sequentially. It is user's responsibility to ensure that a given `bind_worksize` is compatible with the available hardware (see examples for recommendations). 

##### `void galeprot_set_report_level(GALE_Data *gd, int report_level)`
This function sets the level of messages being printed by galeprot function calls in the course of a program. There are 4 `report_level` values available

    GALE_REPORTS_QUIET
    GALE_REPORTS_DEFAULT
    GALE_REPORTS_VERBOSE
    GALE_REPORTS_DEBUG

with the `GALE_REPORTS_DEFAULT ` being the default level. This functions can be called anytime during the course of the program as many time as needed changing the report level of the downstream galeprot function calls. Note that even `GALE_REPORTS_QUIET` still reports some basic messages from some service functions. `GALE_REPORTS_DEBUG` is preserved for future implementations and does not differ from the `GALE_REPORTS_VERBOSE ` at the moment.

##### `void galeprot_set_output_fold(GALE_Data *gd, int output_list)`
This function sets the types of the output by the `galeprot_compute_fold` function. Available options are:

    GALE_RETURN_PNAT_FOLD
    GALE_RETURN_INDEX_FOLD
    GALE_RETURN_DG_FOLD
    GALE_RETURN_EMIN_FOLD
    GALE_RETURN_SPECTRUM_FOLD

1st one states for the probability of a [native state](http://en.wikipedia.org/wiki/Native_state) for each protein sequence, 2nd is for index of the protein structure of the native state of each sequence, 3rd is for the [free energy](http://en.wikipedia.org/wiki/Thermodynamic_free_energy) of the proteins, 4th is for absolute energy level for sequences in their native states (minimal energy) given in the same units as the provided force field, 5th is for the whole energy spectrum of each protein sequence. This is a convenience function and it does not allocate any of the arrays, therefore all of the requested output arrays must be allocated explicitly by the user and set with the `galeprot_set_(x)fold` functions, where `x` states for different output types.







