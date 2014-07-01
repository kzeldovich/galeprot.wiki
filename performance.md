### GALEprot performance


The typical performance of GALEprot while folding 64-mer lattice proteins, assuming 10,000 candidate conformations is ~45kfps (1000 folds per second, or folded sequences per second).
Typical binding performance for binding 4*4*4 proteins in their native conformations is ~2800kbps (1000 binding pairs per second).
See following plot for the hardware comparison.

device | sequence | performance | contacts | L(L-1)/2
--- | --- | --- | --- | ---
Tesla | 27-mer | 331.68kfps | 156 | 351
GeForce | 27-mer | 170.47kfps | 156 | 351
Intel Xeon (1 core)  | 27-mer | XX.XXkfps | 156 | 351
Intel Xeon (4 cores openMP)  | 27-mer | XX.XXkfps | 156 | 351
Tesla | 64-mer | 106kfps | 961 | 2016
GeForce | 64-mer | 45.21kfps | 961 | 2016
Intel Xeon (1 core)  | 64-mer | 0.26kfps | 961 | 2016
Intel Xeon (4 cores openMP)  | 64-mer | 0.92kfps | 961 | 2016
Tesla | 125-mer | 30.89kfps | 3782 | 7750
GeForce | 125-mer | 12.46kfps | 3782 | 7750
Intel Xeon (1 core)  | 125-mer | YY.YYkfps | 3782 | 7750
Intel Xeon (4 cores openMP)  | 125-mer | YY.YYkfps | 3782 | 7750


Here we use following notations:

Tesla = Tesla K20c (ECC mode on)

GeForce = GeForce GTX 660

Intel Xeon = Intel Xeon E5-1620 v2 CPU

(add plot here)