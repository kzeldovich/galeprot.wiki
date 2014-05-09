##### API overview
GALEProt API defines a C structure `GALE_Data` that contains all required parameters and pointers GALEprot needs. All of the API functions require a pointer to `GALE_Data` strcut as a first argument, except for `galeprot_init` and `galeprot_close`, which require pointer to pointer to `GALE_Data` strcut for allocation/deallocation purposes. All of the API functionality managed by the following list of API functions:

- [**galeprot_init(GALE_Data **gd)**](#void-galeprot_initgale_data-gd)
- [**galeprot_init(GALE_Data **gd)**](#void-galeprot_initgale_data-gd)
- [**galeprot_init(GALE_Data **gd)**](#void-galeprot_initgale_data-gd)


- [**galeprot_init(GALE_Data **gd)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_initgale_data-gd)
- [**galeprot_init(GALE_Data **gd)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_initgale_data-gd)
- [**galeprot_init(GALE_Data **gd)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_initgale_data-gd)
- [**galeprot_load_forcefield(GALE_Data *gd, const char *fname)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_load_forcefieldgale_data-gd-const-char-fname)
- [**galeprot_load_contactmap(GALE_Data *gd, const char *fname, int num_conf)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_load_contactmapgale_data-gd-const-char-fname-int-num_conf)
- [**galeprot_load_bind_faces(GALE_Data *gd, const char *fname, int num_conf, int edge_len)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_load_bind_facesgale_data-gd-const-char-fname-int-num_conf-int-edge_len)
- [**galeprot_set_fold_worksize(GALE_Data *gd, int fold_worksize)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_fold_worksizegale_data-gd-int-fold_worksize)
- [**galeprot_set_bind_worksize(GALE_Data *gd, int bind_worksize)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_bind_worksizegale_data-gd-int-bind_worksize)
- [**galeprot_set_report_level(GALE_Data *gd, int report_level)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_report_levelgale_data-gd-int-report_level)
- [**galeprot_set_output_fold(GALE_Data *gd, int output_list)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_output_foldgale_data-gd-int-output_list)
- [**galeprot_set_output_bind(GALE_Data *gd, int output_list)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_output_bindgale_data-gd-int-output_list)
- [**galeprot_set_seqarray(GALE_Data *gd, unsigned char *seqarray, int seqlen, int num_seq)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_seqarraygale_data-gd-unsigned-char-seqarray-int-seqlen-int-num_seq)
- [**galeprot_set_bind_pairs(GALE_Data *gd, int *seq_pairs, int *conf_pairs, int num_pairs)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_bind_pairsgale_data-gd-int-seq_pairs-int-conf_pairs-int-num_pairs)
- [**galeprot_set_pfold(GALE_Data *gd, float *pfold_array)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_pfoldgale_data-gd-float-pfold_array)
- [**galeprot_set_gfold(GALE_Data *gd, float *gfold_array)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_gfoldgale_data-gd-float-gfold_array)
- [**galeprot_set_ifold(GALE_Data *gd, int *ifold_array)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_ifoldgale_data-gd-int-ifold_array)
- [**galeprot_set_efold(GALE_Data *gd, float *efold_array)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_efoldgale_data-gd-float-efold_array)
- [**galeprot_set_sfold(GALE_Data *gd, float *sfold_array)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_sfoldgale_data-gd-float-sfold_array)
- [**galeprot_set_pbind(GALE_Data *gd, float *pbind_array)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_pbindgale_data-gd-float-pbind_array)
- [**galeprot_set_gbind(GALE_Data *gd, float *gbind_array)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_gbindgale_data-gd-float-gbind_array)
- [**galeprot_set_ibind(GALE_Data *gd, int *ibind_array)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_ibindgale_data-gd-int-ibind_array)
- [**galeprot_set_ebind(GALE_Data *gd, float *ebind_array)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_ebindgale_data-gd-float-ebind_array)
- [**galeprot_set_sbind(GALE_Data *gd, float *sbind_array)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_sbindgale_data-gd-float-sbind_array)
- [**galeprot_fold_prepare(GALE_Data *gd)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_fold_preparegale_data-gd)
- [**galeprot_bind_prepare(GALE_Data *gd)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_bind_preparegale_data-gd)
- [**galeprot_fold_unprepare(GALE_Data *gd)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_fold_unpreparegale_data-gd)
- [**galeprot_bind_unprepare(GALE_Data *gd)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_fold_unpreparegale_data-gd)
- [**galeprot_fold_compute(GALE_Data *gd, float fold_temp)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_fold_computegale_data-gd-float-fold_temp)
- [**galeprot_bind_compute(GALE_Data *gd, float bind_temp)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_bind_computegale_data-gd-float-bind_temp)
- [**galeprot_close(GALE_Data **gd)**](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_closegale_data-gd)





##### `void galeprot_init(GALE_Data **gd)`
This function intitalizes the GALEProt library and must be called only once, before any other GALEProt calls. This function allocates an instance of `gd` structure and checks if there is a compatible nvidia GPU available.

##### `void galeprot_load_forcefield(GALE_Data *gd, const char *fname)`
This function loads a matrix of pairwise interaction energies between the 20 amino acid types ([MJ96 matrix](http://www.sciencedirect.com/science/article/pii/S002228369690114X) for example). The second argument of the function is the file name to load the force field from. The following 3 column file format is expected:
```C
C L -2.33
I R -1.50
...
```
The first two columns are space separated amino acid types, and the third column is the energy of a given pair. The force field must be symmetric, so that e.g. `C L` and `L C` pairs have the same interaction energy. There must be between 210 and 400 lines in the file, covering all possible amino acid pairs. The function also allocates the memory for the force field on both host and device, and copies the force field to device memory. The function does not check is the provided force field makes sense, so it is user's responsibility to ensure it is the case.

##### `void galeprot_load_contactmap(GALE_Data *gd, const char *fname, int num_conf)`
This function loads [contact maps](http://en.wikipedia.org/wiki/Protein_contact_map) for `num_conf` [lattice protein](http://en.wikipedia.org/wiki/Lattice_protein) conformations from the file `fname`. 3 column format of the file is expected:
```C
0 16 26
0 3 18
    ...
```
The first entry is the conformation index, followed by two indexes of contacting residues in the protein sequence (zero based numbering is assumed for residues in sequences). All contacts for a given protein structure must be sequential in the file. Conformations must also be listed sequentially in the file, with zero based continuous numbering. If there are more than `num_conf` structures in the file, the function will only load the first `num_conf` structures, with indexes from `0` to  `num_conf-1`. The function analyses loaded conformational space and translates contact maps into a compressed format that is used for lattice protein folding on the GPU. The function does all necessary host and device memory allocations and copying.

##### `void galeprot_load_bind_faces(GALE_Data *gd, const char *fname, int num_conf, int edge_len)`
This function loads surface residue indexes for a given set of protein structures, grouped by location on a face of a cube representing given lattice protein structure. Name of the file with surface residues expected as the 2nd argument `fname`. This function reads surface residues for `num_conf` conformations. Function expects following file format:
```C
0 0 3 15 26 7 ... 11
0 1 0 9 23 0 4 ... 10
    ...
```
1st entry here is the lattice protein structure index ranging from 0 to `num_conf -1` (one to one correspondence with indexes in the contact maps is expected, but it is user who must ensure that this is the case), 2nd one is the index of the face of the cube (there are 6 faces and indexes range from 0 to 5), 3rd one is the index of the orientation of a given face (4 orientations and index ranging from 0 to 3), then `edge_len*edge_len` of residue indexes are expected on the same row, where `edge_len` is the number of residues residing on the cube's edge. `edge_len` is provided explicitly as the 4th function argument and it can be 3, 4 or 5, corresponding to the 3*3*3 , 4*4*4 and 5*5*5 cubic lattices. In total there are 24 rows expected per each protein structure as there are 6 faces by 4 orientations each. This function does all necessary host and device memory allocations and copying.

##### `void galeprot_set_fold_worksize(GALE_Data *gd, int fold_worksize)`
This function sets the number of sequences being processed on the GPU at the same time. Due to limited RAM and other constraints, the number of protein sequences that can be simultaneously folded on GPU is limited, so input sequences are split into chunks of `fold_worksize` size. Chunks are then processed sequentially. A typical value of `fold_worksize` is 5,000 for recent hardware. Very small values of `work_size` will impact performance, while large values can lead to out-of-memory situations. It is user's responsibility to ensure that a given `fold_worksize` is compatible with the available hardware (see examples for recommendations). 

##### `void galeprot_set_bind_worksize(GALE_Data *gd, int bind_worksize)`
This function sets the size of the chunk of the sequence pairs being processed on the GPU at the same time. Due to memory and other limitations, the number of lattice protein sequences whose interactions will be calculated on the GPU at the same time is limited, so the total amount of sequence pairs is split into chunks of `bind_worksize` size to be processed sequentially. It is user's responsibility to ensure that a given `bind_worksize` is compatible with the available hardware (see examples for recommendations). 

##### `void galeprot_set_report_level(GALE_Data *gd, int report_level)`
This function sets the detail of messages being printed by galeprot function calls as they execute. There are four `report_level` values available
```C
GALE_REPORTS_QUIET
GALE_REPORTS_DEFAULT
GALE_REPORTS_VERBOSE
GALE_REPORTS_DEBUG
```
with the `GALE_REPORTS_DEFAULT ` being the default level. This function can be called anytime during the course of the program as many time as needed, changing the report level of subsequent galeprot function calls. Note that even `GALE_REPORTS_QUIET` still reports some basic messages from some service functions. Currently, `GALE_REPORTS_DEBUG` is reserved, and does not differ from the `GALE_REPORTS_VERBOSE`.

##### `void galeprot_set_output_fold(GALE_Data *gd, int output_list)`
This function sets the types of the output values of `galeprot_compute_fold` function. Available options are:
```C
GALE_RETURN_PNAT_FOLD
GALE_RETURN_INDEX_FOLD
GALE_RETURN_DG_FOLD
GALE_RETURN_EMIN_FOLD
GALE_RETURN_SPECTRUM_FOLD
```
1st one states for the probability of a [native state](http://en.wikipedia.org/wiki/Native_state) for each protein sequence, 2nd is for index of the protein structure of the native state of each sequence (between 0 and `num_conf`, 3rd is for the [free energy](http://en.wikipedia.org/wiki/Thermodynamic_free_energy) of the proteins, 4th is for the contact energy of sequences in their native states (minimum energy) given in the same units as the force field, 5th is for the complete energy spectrum of each protein sequence. This is a convenience function and it does not allocate any of the arrays, therefore all of the requested output arrays must be allocated explicitly by the user and set with one or several corresponding [`galeprot_set_Xfold, X=s,p,g,i,e`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_pfoldgale_data-gd-float-pfold_array) function calls. Note that `galeprot_set_Xfold, X=s,p,g,i,e` overwrites the output report flag value for folding. See [`galeprot_set_Xfold`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_pfoldgale_data-gd-float-pfold_array) for further details.

##### `void galeprot_set_output_bind(GALE_Data *gd, int output_list)`
This function sets the types of the output values of `galeprot_compute_bind` function. Available options are:
```C
GALE_RETURN_PNAT_BIND
GALE_RETURN_INDEX_BIND
GALE_RETURN_DG_BIND
GALE_RETURN_EMIN_BIND
GALE_RETURN_SPECTRUM_BIND
```
1st one states for the probability of the bound native state for each pairs of protein sequences, 2nd is for index of the binding configuration of the native state of each pair of sequences (between `0` and `143`), 3rd is for the binding free energy of the protein pairs, 4th is the lowest bound energy for protein pairs given in the same units as the force field, 5th is for the complete binding energy spectrum (144 entries, states for 6 faces in combination with 6 faces in 4 orientations) of each protein pair. This is a convenience function and it does not allocate any of the arrays, therefore all of the requested output arrays must be allocated explicitly by the user and set with one or several corresponding [`galeprot_set_Xbind, X=p,s,g,i,e`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_pbindgale_data-gd-float-pbind_array) function calls. Note that `galeprot_set_Xbind, X=s,p,g,i,e` overwrites the output report flag value for binding. See [`galeprot_set_Xbind`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_pbindgale_data-gd-float-pbind_array) for further details.

##### `void galeprot_set_seqarray(GALE_Data *gd, unsigned char *seqarray, int seqlen, int num_seq)`
This function sets the array with sequences that will be processed on the device. The array with `num_seq` sequences of `seqlen` length each must be allocated by the user before calling this function. The `unsigned char *seqarray` is expected to be in an indexed form, i.e., instead of 20-letter amino acid code there must be numbers from `0..19` corresponding to the list of amino acids in a following order: `CMFILVWYAGTSNQDEHRKP`, so that sequence `CILKPWM...` represented as `{0,3,4,18,19,6,2,...}`. Gaps are allowed, and must be coded with the index `20`. "Interaction energy" with the gap is hardcoded as `0.0f` in the force field matrix. It is user's responsibility to deallocate host array referred here as `*seqarray`.

##### `void galeprot_set_bind_pairs(GALE_Data *gd, int *seq_pairs, int *conf_pairs, int num_pairs)`
This function sets the array `int *seq_pairs` with indexes of the sequences (indexes in `*seqarray` array, see `galeprot_set_seqarray ` description for details) that needs to bound together in pairs, and the array `int *conf_pairs` of corresponding lattice protein conformations. Number of pairs `num_pairs` must be explicitly provided as the last argument of this function, but it is user's responsibility to ensure that there are exactly `num_pairs` pairs of indexes both in `*seq_pairs` and in  `*conf_pairs`. It is also user's responsibility to ensure that neither of indexes in `*seq_pairs` exceed `num_seq`, and that neither of indexes in `*conf_pairs` exceed `num_conf`.


##### `void galeprot_set_pfold(GALE_Data *gd, float *pfold_array)`
This function sets the probability of a native state output array `*pfold_array` to copy the results of computations into. The `*pfold_array` array must be user allocated on the host prior to the call of this function. The size of the array is expected to be `num_seq`, as number of native state probabilities correspond to the number of provided sequences (it is user's responsibility to ensure the match of the array size). Call of this function overwrites the `GALE_RETURN_PNAT_FOLD` flag for the output type (see `galeprot_set_output_fold` description), so that the computation result will be copied to `*pfold_array` even if user did not set corresponding flag in the `galeprot_set_output_fold` call.

##### `void galeprot_set_gfold(GALE_Data *gd, float *gfold_array)`
This function sets the free energy of a native state output array `*gfold_array` to copy the results of computations into. The `*gfold_array` array must be user allocated on the host prior to the call of this function. The size of the array is expected to be `num_seq`, as number of native states correspond to the number of provided sequences (it is user's responsibility to ensure the match of the array size). Call of this function overwrites the `GALE_RETURN_DG_FOLD` flag for the output type (see `galeprot_set_output_fold` description), so that the computation result will be copied to `*pfold_array` even if user did not set corresponding flag in the `galeprot_set_output_fold` call.

##### `void galeprot_set_ifold(GALE_Data *gd, int *ifold_array)`
This function sets the index of a native state output array `*ifold_array` to copy the results of computations into. The `*ifold_array` array must be user allocated on the host prior to the call of this function. The size of the array is expected to be `num_seq`, as number of native states corresponds to the number of provided sequences (it is user's responsibility to ensure the match of the array size). Call of this function overwrites the `GALE_RETURN_INDEX_FOLD` flag for the output type (see `galeprot_set_output_fold` description), so that the computation result will be copied to `*Ifold_array` even if user did not set corresponding flag in the `galeprot_set_output_fold` call.

##### `void galeprot_set_efold(GALE_Data *gd, float *efold_array)`
This function sets the energy level of a native state output array `*efold_array` to copy the results of computations into. The `*efold_array` array must be user allocated on the host prior to the call of this function. The size of the array is expected to be `num_seq`, as number of native states corresponds to the number of provided sequences (it is user's responsibility to ensure the match of the array size). Call of this function overwrites the `GALE_RETURN_EMIN_FOLD` flag for the output type (see `galeprot_set_output_fold` description), so that the computation result will be copied to `*efold_array` even if user did not set corresponding flag in the `galeprot_set_output_fold` call.

##### `void galeprot_set_sfold(GALE_Data *gd, float *sfold_array)`
This function sets the whole spectrum per sequence output array `*sfold_array` to copy the results of computations into. The `*sfold_array` array must be user allocated on the host prior to the call of this function. The size of the array is expected to be `num_seq` by `num_conf`, as there are `num_conf` energy levels for each sequence, and there are `num_seq` sequences in total (it is user's responsibility to ensure the match of the array size). Call of this function overwrites the `GALE_RETURN_SPECTRUM_FOLD` flag for the output type (see `galeprot_set_output_fold` description), so that the computation result will be copied to `*sfold_array` even if user did not set corresponding flag in the `galeprot_set_output_fold` call.

##### `void galeprot_set_pbind(GALE_Data *gd, float *pbind_array)`
This function sets the probability of a native state output array `*pbind_array` to copy the results of computations into. The `*pbind_array` array must be user allocated on the host prior to the call of this function. The size of the array is expected to be `num_seq`, as number of native state probabilities correspond to the number of provided sequences (it is user's responsibility to ensure the match of the array size). Call of this function overwrites the `GALE_RETURN_PNAT_BIND` flag for the output type (see `galeprot_set_output_bind` description), so that the computation result will be copied to `*pbind_array` even if user did not set corresponding flag in the `galeprot_set_output_bind` call.

##### `void galeprot_set_gbind(GALE_Data *gd, float *gbind_array)`
This function sets the free energy of a native state output array `*gfold_array` to copy the results of computations into. The `*gfold_array` array must be user allocated on the host prior to the call of this function. The size of the array is expected to be `num_seq`, as number of native states correspond to the number of provided sequences (it is user's responsibility to ensure the match of the array size). Call of this function overwrites the `GALE_RETURN_DG_BIND` flag for the output type (see `galeprot_set_output_fold` description), so that the computation result will be copied to `*pfold_array` even if user did not set corresponding flag in the `galeprot_set_output_fold` call.

##### `void galeprot_set_ibind(GALE_Data *gd, int *ibind_array)`
This function sets the index of a native state output array `*ifold_array` to copy the results of computations into. The `*ifold_array` array must be user allocated on the host prior to the call of this function. The size of the array is expected to be `num_seq`, as number of native states corresponds to the number of provided sequences (it is user's responsibility to ensure the match of the array size). Call of this function overwrites the `GALE_RETURN_INDEX_BIND` flag for the output type (see `galeprot_set_output_fold` description), so that the computation result will be copied to `*Ifold_array` even if user did not set corresponding flag in the `galeprot_set_output_fold` call.

##### `void galeprot_set_ebind(GALE_Data *gd, float *ebind_array)`
This function sets the energy level of a native state output array `*ebind_array` to copy the results of computations into. The `*ebind_array` array must be user allocated on the host prior to the call of this function. The size of the array is expected to be `num_seq`, as number of native states corresponds to the number of provided sequences (it is user's responsibility to ensure the match of the array size). Call of this function overwrites the `GALE_RETURN_EMIN_BIND` flag for the output type (see `galeprot_set_output_bind` description), so that the computation result will be copied to `*ebind_array` even if user did not set corresponding flag in the `galeprot_set_output_bind` call.

##### `void galeprot_set_sbind(GALE_Data *gd, float *sbind_array)`
This function sets the whole spectrum per sequence output array `*sbind_array` to copy the results of computations into. The `*sfold_array` array must be user allocated on the host prior to the call of this function. The size of the array is expected to be `num_seq` by `num_conf`, as there are `num_conf` energy levels for each sequence, and there are `num_seq` sequences in total (it is user's responsibility to ensure the match of the array size). Call of this function overwrites the `GALE_RETURN_SPECTRUM_BIND` flag for the output type (see `galeprot_set_output_bind` description), so that the computation result will be copied to `*sbind_array` even if user did not set corresponding flag in the `galeprot_set_output_bind` call.

##### `void galeprot_fold_prepare(GALE_Data *gd)`
This function allocates (and reallocates if needed) all internal device arrays required for protein folding. This function must be called prior any folding computations on the device. This function also must be recalled prior folding computations each time user updates the processing work size with [`galeprot_set_fold_worksize`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_fold_worksizegale_data-gd-int-fold_worksize) API call. This function also checks device memory usage with [`cudaMemGetInfo`](http://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__MEM.html#group__CUDA__MEM_1g808f555540d0143a331cc42aa98835c0), it will alert user than if memory usage exceeds 80% and output memory usage infomation if report output level is set as `GALE_REPORTS_VERBOSE` (see [`galeprot_set_report_level`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_report_levelgale_data-gd-int-report_level) for details).


##### `void galeprot_bind_prepare(GALE_Data *gd)`
This function allocates (and reallocates if needed) all internal device arrays required for protein binding. This function must be called prior any binding computations on the device. This function also must be recalled prior binding computations each time user updates the processing work size with [`galeprot_set_bind_worksize`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_fold_worksizegale_data-gd-int-bind_worksize) API call. This function also checks device memory usage with [`cudaMemGetInfo`](http://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__MEM.html#group__CUDA__MEM_1g808f555540d0143a331cc42aa98835c0), it will alert user than if memory usage exceeds 80% and output memory usage infomation if report output level is set as `GALE_REPORTS_VERBOSE` (see [`galeprot_set_report_level`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_report_levelgale_data-gd-int-report_level) for details).


##### `void galeprot_fold_unprepare(GALE_Data *gd)`
This function deallocates all internal device arrays required for protein folding. Internal arrays for folding computations may consume significant amount of the device memory, thereby it is important to free such a memory before switching to binding computations. It is user's responsibility to call this function before switching to binding type of computations.


##### `void galeprot_bind_unprepare(GALE_Data *gd)`
This function deallocates all internal device arrays required for protein binding. Internal arrays for binding computations may consume significant amount of the device memory, thereby it is important to free such a memory before switching to folding computations. It is user's responsibility to call this function before switching to folding type of computations.


##### `void galeprot_fold_compute(GALE_Data *gd, float fold_temp)`
This function performs protein folding computations. This function performs folding at temperature `fold_temp` for `num_seq` protein sequences referred by the pointer to user's allocated host array `*seqarray` and set with the API function [`galeprot_set_seqarray`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_seqarraygale_data-gd-unsigned-char-seqarray-int-seqlen-int-num_seq). Folding computations are performed on device in chunks of `fold_worksize` size, set by the API function [`galeprot_set_fold_worksize`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_fold_worksizegale_data-gd-int-fold_worksize). Results of the folding computations are copied to the host arrays referred by pointers provided by user with the API functions [`galeprot_set_Xfold, X=p,s,g,i,e`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_pfoldgale_data-gd-float-pfold_array). Description of [`galeprot_set_output_fold`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_output_foldgale_data-gd-int-output_list) provides detailed information on the result output options, while usage of this function itself is not neccessary: all output options specified with `galeprot_set_output_fold` must be linked with actual user allocated arrays with the corresponding `galeprot_set_Xfold` function, but it is not required to call `galeprot_set_output_fold` if desired output array pointers are alredy provided by `galeprot_set_Xfold`.


##### `void galeprot_bind_compute(GALE_Data *gd, float bind_temp)`
This function performs protein binding computations. This function performs binding at temperature `bind_temp` for `num_pairs` of protein sequence pairs referred by the pointer `*seq_pairs` to the user allocated host array of sequence indexes (pointer to the array of correpoding conformations is provided via `*conf_pairs`) and set with the API function [`galeprot_set_bind_pairs`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_bind_pairsgale_data-gd-int-seq_pairs-int-conf_pairs-int-num_pairs). Binding computations are performed on device in chunks of `bind_worksize` size, set by the API function [`galeprot_set_bind_worksize`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_bind_worksizegale_data-gd-int-bind_worksize). Results of the binding computations are copied to the host arrays referred by pointers provided by user with the API functions [`galeprot_set_Xbind, X=p,s,g,i,e`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_pbindgale_data-gd-float-pbind_array). Description of [`galeprot_set_output_bind`](https://github.com/kzeldovich/galeprot/wiki/GALEProt-API-specification#void-galeprot_set_output_bindgale_data-gd-int-output_list) provides detailed information on the result output options, while usage of this function itself is not neccessary: all output options specified with `galeprot_set_output_bind` must be linked with actual user allocated arrays with the corresponding `galeprot_set_Xbind` function, but it is not required to call `galeprot_set_output_bind` if desired output array pointers are alredy provided by `galeprot_set_Xbind`.


##### `void galeprot_close(GALE_Data **gd)`
This function frees all the internal memory allocations done by the GALEProt API (both host and device), and it must be called in the end of the programm using the API.





























