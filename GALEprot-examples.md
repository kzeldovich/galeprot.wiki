First example provided with the `main.cpp` program, is a simple demonstration of GALEprot capabilities. Compilation of the source code is performed with the simple `compile.sh` script and the resulting executable placed in a `build/` folder. Program takes 12 command line arguments:
```C++
    // name of the file with the force field 
    char *f_field_fname = argv[1];
    // name of the file with the contact maps
    char *str_file_name = argv[2];
    // number of conformations (contact maps) 
    if (sscanf(argv[3],"%d",&num_conf) != 1) //failure exit ...
    // name of the file with the face residues (same indexing as for cont. maps)
    char *faces_b_fname = argv[4];
    // number of conformations in a faces file  
    if (sscanf(argv[5],"%d",&num_conf_bind) != 1) // failure exit ...
    // residues on the protein lattice's edge 
    if (sscanf(argv[6],"%d",&edge_len) != 1) // failure exit ...
    // name of the file with sequences to fold
    char *seq_file_name = argv[7];
    // number of sequences being folded per GPU iteration  
    if (sscanf(argv[8],"%d",&fold_wsize) != 1) // failure exit
    // name of the file with the indexes of proteins to be bound (in native states) 
    char *bind_filename = argv[9];
    // number of sequences being bound per GPU iteration  
    if (sscanf(argv[10],"%d",&bind_wsize) != 1) // failure exit
    // name of the file with folding output  
    char *fold_out_fname = argv[11];
    // name of the file with binding output  
    char *bind_out_fname = argv[12];

```

Given the `num_conf == num_conf_bind`, program proceeds with the reading of the input files. Reading files with sequences and pair of proteins to bind is done by simple C-style functions. Then program allocates some of the output arrays on the host. Going further, program loads the given task's "constants", such as the force field, contact maps for a given number of lattice proteins conformations and indexes of the residues located on the lattice cubes, representing protein conformations. This loading is done by the functions provided in the API, and they handle all the allocations and boundary checks inside. In the next step, program sets size of the chunks for folding and binding, that will be processed by the GPU in a single iteration. Setting these chunk sizes must precede allocations of temporary device arrays, because their size is determined by the fold and bind work sizes. Also host allocated arrays with sequences, binding pairs and arrays for folding/binding output must be connected with the internal API structure, which is done by the following block of `_set_` functions. After that program allocates all internal device arrays with the `_prepare` function, and then it finally runs the folding computations. Computations are surrounded by the [execution time measurement functions](http://www.guyrutenberg.com/2007/09/22/profiling-code-using-clock_gettime/), and followed by the `pritnf` of the performance information. Results of the folding computations are used in order to determine native conformations of the protein pairs to be bound. The program cleans up some device memory from temporary folding arrays with `unprepare` function, and computes binding after proper preparation. Binding execution time is also measured, and performance information is printed to stdout. Program finishes with the file output of the folding and binding results and the proper clean up of the user allocated arrays and arrays being allocated by the API itself.





Two subsequent examples demonstrate how to use it to fold lattice proteins (calculate the average folding free energy and probability to be in the native state as function of temperature), and design lattice proteins with desired stability.