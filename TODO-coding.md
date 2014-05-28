Now we have to make our GALEprot API comply with the specification!


- [x] galeprot_init - choosing a device??? cudaSetDevice(argv) or whatever  ... **KZ galeprot_init( gd, device_id); define constant GALEPROT_DEVICE_AUTO (=-1, force choose device number zero). In default reporting mode, print list of devices on the system**
- [x] galeprot_load_forcefield - new file format; requires 400 entries exactly. MJ[i,20]=0
- [x] galeprot_load_contactmap - simplify, comply with API.  Our API isn't about reading files ...
- [x] galeprot_load_bind_faces - simplify, comply with API.  Our API isn't about reading files ...
- [x] galeprot_set_fold_worksize - looks fine already
- [x] galeprot_set_bind_worksize - already fine
- [x] galeprot_set_report_level - OK, just assignment is inside
- [x] galeprot_set_output_fold - OK
- [x] galeprot_set_output_bind - OK
- [x] galeprot_set_seqarray - check it anyway
- [x] galeprot_set_bind_pairs - check it anyway
- [x] galeprot_set_pfold
- [x] galeprot_set_gfold - OK!!!
- [x] galeprot_set_ifold
- [x] galeprot_set_efold - OK!!
- [x] galeprot_set_sfold - OK!!
- [x] galeprot_set_pbind
- [x] galeprot_set_gbind - OK!!
- [x] galeprot_set_ibind
- [x] galeprot_set_ebind
- [x] galeprot_set_sbind - OK !!!
- [x] galeprot_fold_prepare  - check
- [x] galeprot_bind_prepare - check
- [x] galeprot_fold_unprepare SEQARRAY !!??? what to do with it ? **KZ free the array on device, do not do anything to host array; TO DISCUSS: set gd-pointer to host seqarray to NULL? Must make sure that fold_compute fails is fold_prepare has not been called, and consider sequences of fold_prepare and fold_unprepare**
- [x] galeprot_bind_unprepare !!!!??? kinda same question .....
- [x] galeprot_fold_compute POLISH FINISH ...
- [x] galeprot_bind_compute POLISH FINISH , NEW ALGO (KERNELS), SEQARRAY ISSUE!!!!!!!!
- [x] galeprot_close - kinda fine


First iteration list is motley done by now. Second TODO list is for sm_20 support. We'll write down CUDA kernels currently using sm_30 features, which therefore needs to be rewritten for sm_20 architecture:

- [ ] lock();
- [ ] unlock();
- [ ] kernel_convert_seq_lut_v2();
- [ ] sub_exp_reduction();
- [ ] experimental_reduction2D();
- [ ] min_reduction2D_unified();
- [ ] min_reduction2D_oneblockx();
- [ ] kernel_invert_Z();
- [ ] get_seq_pairwise_vector();
- [ ] get_binding_spectra_coords();
- [ ] get_binding_spectra_coords_FF();
- [ ] combine_spectra_skeleton_seqseq();
- [ ] combine_spectra_skeleton_seqseq_FF();
- [ ] min_reduction2D_144();
- [ ] sub_exp_reduction144();
