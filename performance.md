### GALEprot performance


The typical performance of GALEprot while folding 64-mer lattice proteins, assuming 10,000 candidate conformations is ~45kfps (1000 folds per second, or folded sequences per second).
Typical binding performance for binding 4*4*4 proteins in their native conformations is ~2800kbps (1000 binding pairs per second).
See following plot for the hardware comparison.

device | sequence | performance | contacts | L(L-1)/2
--- | --- | --- | --- | ---
Tesla | 27-mer | 331.68kfps | 156 | 351
GeForce | 27-mer | 170.47kfps | 156 | 351
Intel Xeon (1 core)  | 27-mer | 0.63kfps | 156 | 351
Intel Xeon (4 cores openMP)  | 27-mer | 2.39kfps | 156 | 351
Tesla | 64-mer | 106kfps | 961 | 2016
GeForce | 64-mer | 45.21kfps | 961 | 2016
Intel Xeon (1 core)  | 64-mer | 0.26kfps | 961 | 2016
Intel Xeon (4 cores openMP)  | 64-mer | 0.92kfps | 961 | 2016
Tesla | 125-mer | 30.89kfps | 3782 | 7750
GeForce | 125-mer | 12.46kfps | 3782 | 7750
Intel Xeon (1 core)  | 125-mer | 0.12kfps | 3782 | 7750
Intel Xeon (4 cores openMP)  | 125-mer | 0.47kfps | 3782 | 7750
Tesla | CATH | 111.23kfps | 5653 | 5995
GeForce | CATH | 46.71kfps | 5653 | 5995
Intel Xeon (1 core)  | CATH | 0.23kfps | 5653 | 5995
Intel Xeon (4 cores openMP)  | CATH | 0.86kfps | 5653 | 5995

Here we use following notations:

Tesla = Tesla K20c (ECC mode on)

GeForce = GeForce GTX 660

Intel Xeon = Intel Xeon E5-1620 v2 CPU (3.7 GHz)

Data shown for CATH protein domains is of lengths 90-110  and is based on the 1644 structures.
Beware, though, that CPU version of the program has some problems with the convergence, because there is no Emin cancellation in the Pnat computations!

(add plot here)


Binding performance notes: Konstantin's serial CPU implementation of binding achieves ~67 kbps (look for cpu-bind folder), while our fastest GPU version achieves 4,5 Mbps using Tesla K20 - speed up is around 70 times! One must note that cpu-bind might not perform Pbind calculation or something else, so the result is a bit biased in cpu's favor. Nevertheless we'll report "almost 2 magnitudes faster performance".
