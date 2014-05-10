Now we have to make our GALEprot API comply with the specification!


- [ ] galeprot_init - there must be something about choosing a device??? cudaSetDevice(0) or whatever  ...
- [ ] galeprot_load_forcefield - update file format, simplify code. Our API isn't about reading files ...
- [ ] galeprot_load_contactmap - simplify, comply with API.  Our API isn't about reading files ...
- [ ] galeprot_load_bind_faces - simplify, comply with API.  Our API isn't about reading files ...
- [x] galeprot_set_fold_worksize - looks fine already
- [x] galeprot_set_bind_worksize - already fine
- [ ] galeprot_set_report_level - comply API
- [ ] galeprot_set_output_fold - comply API
- [ ] galeprot_set_output_bind - create in a first place!!!!!!!
- [ ] galeprot_set_seqarray check it anyway
- [ ] galeprot_set_bind_pairs check it anyway
- [x] galeprot_set_pfold
- [ ] galeprot_set_gfold create it!!!
- [x] galeprot_set_ifold
- [ ] galeprot_set_efold create!!
- [ ] galeprot_set_sfold create!!
- [x] galeprot_set_pbind
- [ ] galeprot_set_gbind create!!
- [ ] galeprot_set_ibind(GALE_Data *gd, int *ibind_array)
galeprot_set_ebind(GALE_Data *gd, float *ebind_array)
galeprot_set_sbind(GALE_Data *gd, float *sbind_array)
galeprot_fold_prepare(GALE_Data *gd)
galeprot_bind_prepare(GALE_Data *gd)
galeprot_fold_unprepare(GALE_Data *gd)
galeprot_bind_unprepare(GALE_Data *gd)
galeprot_fold_compute(GALE_Data *gd, float fold_temp)
galeprot_bind_compute(GALE_Data *gd, float bind_temp)
galeprot_close(GALE_Data **gd)