### GALEprot performance


The typical performance of GALEprot while folding 64-mer lattice proteins, assuming 10,000 candidate conformations is ~45kfps (1000 folds per second, or folded sequences per second).
Typical binding performance for binding 4*4*4 proteins in their native conformations is ~2800kbps (1000 binding pairs per second).
See following plot for the hardware comparison.

device | sequence | performance | contacts | L(L-1)/2
--- | --- | --- | --- | ---
Tesla K20c (ECC) | 27-mer | 331.68kfps | 156 | 351
GeForce GTX 660 | 27-mer | 170.47kfps | 156 | 351
Intel Xeon E5-1620 v2 CPU\ (1 core)  | 27-mer | XX.XXkfps | 156 | 351
Intel Xeon E5-1620 v2 CPU\ (4 cores openMP)  | 27-mer | XX.XXkfps | 156 | 351
Tesla K20c (ECC) | 64-mer | 106kfps | 961 | 2016
GeForce GTX 660 | 64-mer | 45.21kfps | 961 | 2016
Intel Xeon E5-1620 v2 CPU (1 core)  | 64-mer | 45.21kfps | 961 | 2016
Intel Xeon E5-1620 v2 CPU (4 cores openMP)  | 64-mer | 45.21kfps | 961 | 2016
Tesla K20c (ECC) | 125-mer | 30.89kfps | 3782 | 7750
GeForce GTX 660 | 125-mer | 12.46kfps | 3782 | 7750
Intel Xeon E5-1620 v2 CPU (1 core)  | 125-mer | 12.46kfps | 3782 | 7750
Intel Xeon E5-1620 v2 CPU (4 cores openMP)  | 125-mer | 12.46kfps | 3782 | 7750

(add plot here)