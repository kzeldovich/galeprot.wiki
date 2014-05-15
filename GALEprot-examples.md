First example provided with the `main.cpp` program, is a simple demonstration of GALEprot capabilities. Compilation of the source code is performed with the simple `compile.sh` script and the resulting executable placed in a `build/` folder. Program takes several command line arguments:
```C++
    char *f_field_fname = argv[1];
    char *str_file_name = argv[2];
    if (sscanf(argv[3],"%d",&num_conf) != 1) { fprintf(stderr, "3rd arg is NumConf as int\n"); exit(1); }
    char *faces_b_fname = argv[4];
    if (sscanf(argv[5],"%d",&num_conf_bind) != 1) { fprintf(stderr, "5rd arg is NumConfBind as int\n"); exit(1); }
    if (sscanf(argv[6],"%d",&edge_len) != 1) { fprintf(stderr, "6rd arg is EdgeLen as int\n"); exit(1); }
    // in/out stuff ...
    char *seq_file_name = argv[7];
    if (sscanf(argv[8],"%d",&fold_wsize) != 1) { fprintf(stderr, "8th arg is FoldChunkSize as int\n"); exit(1); }
    char *bind_filename = argv[9];
    if (sscanf(argv[10],"%d",&bind_wsize) != 1) { fprintf(stderr, "10th arg is BindChunkSize as int\n"); exit(1); }
    char *fold_out_fname = argv[11];
    char *bind_out_fname = argv[12];

```




The two examples supplied with GALEprot demonstrate how to use it to fold lattice proteins (calculate the average folding free energy and probability to be in the native state as function of temperature), and design lattice proteins with desired stability.