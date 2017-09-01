Abstract
========
Slice-timing correction, motion-correction, smoothing, and those kinds or things can be done natively using just the numpy / scipy stack.


pyaffineprep
============

```
usage: pyaffineprep.py [-h] [--do-stc] [--no-mc] [--no-coreg] [--resample]
                       [--participant_label PARTICIPANT_LABEL [PARTICIPANT_LABEL ...]]
                       [-t TASK_ID] [-r RUN_ID]
                       bids_dir output_dir {participant}

pyaffineprep

positional arguments:
  bids_dir              the root folder of a BIDS valid dataset (sub-XXXXX folders should be found at the top level in this folder).
  output_dir            the output path for the outcomes of preprocessing and visual reports
  {participant}         processing stage to be run, only "participant" in the case of pyaffineprep (see BIDS-Apps specification).

optional arguments:
  -h, --help            show this help message and exit
  --do-stc              do slice-timing correction
  --no-mc               disable motion-correction
  --no-coreg            disable coregistration (to anat)
  --resample            apply transformations to output images at the end

Options for filtering BIDS queries:
  --participant_label PARTICIPANT_LABEL [PARTICIPANT_LABEL ...], --participant-label PARTICIPANT_LABEL [PARTICIPANT_LABEL ...]
                        one or more participant identifiers (the sub- prefix can be removed)
  -t TASK_ID, --task-id TASK_ID
                        select a specific task to be processed
  -r RUN_ID, --run-id RUN_ID
                        select a specific run id to be processed
```

Sample terminal log
===================
```
NODE> Motion Correction
170901-16:28:29,847 root WARNING:
	 [MemorizedFunc(func=<bound method MRIMotionCorrection.fit of {'verbose': True, 'sep': 4, 'quality': 0.9, 'interp': 3, 'n_sessions': 1, 'n_iterations': 64, 'tol': 1e-08, 'fwhm': 5.0, 'lkp': [0, 1, 2, 3, 4, 5]}>, cachedir='/home/elvis/Downloads/output_dir/sub-1/cache_dir/joblib')]: Computing func fit, argument hash 90c32d886e7e0532c19c228b78f5f436 in directory /home/elvis/Downloads/output_dir/sub-1/cache_dir/joblib/pyaffineprep/realign/MRIMotionCorrection/fit/90c32d886e7e0532c19c228b78f5f436
________________________________________________________________________________
[Memory] Calling pyaffineprep.realign.MRIMotionCorrection.fit...
fit([ '/home/elvis/mnt/32-bit-system/home/elvis/drago/storage/data/openfmri/bids/ds105/sub-1/func/sub-1_task-objectviewing_run-02_bold.nii.gz'])
			Intra-session registration: Realigning session 1/1...
			Eliminating unimportant voxels (target quality: 0.9)...
				Eliminating 11835 voxels (current quality = 1.0)...
				Eliminating 10652 voxels (current quality = 0.998960107863)...
				Eliminating 9587 voxels (current quality = 0.995788607339)...
				Eliminating 8628 voxels (current quality = 0.989514180917)...
				Eliminating 7765 voxels (current quality = 0.977892808642)...
				Eliminating 6989 voxels (current quality = 0.957658292032)...
				Eliminating 6290 voxels (current quality = 0.926126769538)...
			...done; eliminated 61746 voxels.

			Registering volumes to reference ( = volume 1)...
				0.0001311    -0.003888    -0.03693     0.0004       0.00117      0.00154      |  inf
				-0.001269    0.0003669    0.005656     -5.775e-05   -0.000229    -0.000267    |  0.037264
				0.0003817    -7.711e-05   -0.0007497   1.04e-05     4.352e-05    4.937e-05    |  0.0026155
				-8.886e-05   7.303e-06    9.276e-05    -2.242e-06   -8.254e-06   -9.136e-06   |  9.5076e-05
				1.874e-05    2.724e-06    -7.143e-06   7.477e-07    1.543e-06    1.648e-06    |  3.5446e-06
				-3.713e-06   -4.318e-06   -2.886e-06   -4.288e-07   -2.479e-07   -2.646e-07   |  1.7063e-06
				7.529e-07    4.463e-06    4.302e-06    3.708e-07    5.449e-09    4.427e-09    |  7.2085e-06
				-1.814e-07   -4.474e-06   -4.508e-06   -3.602e-07   3.993e-08    4.45e-08     |  8.226e-06
				7.231e-08    4.474e-06    4.539e-06    3.582e-07    -4.842e-08   -5.371e-08   |  8.4134e-06
				-5.16e-08    -4.474e-06   -4.544e-06   -3.579e-07   5.001e-08    5.544e-08    |  8.448e-06
...

NODE> Coregistration func -> anat
170901-16:30:05,25 root WARNING:
	 [MemorizedFunc(func=<bound method Coregister.fit of {'cost_fun': 'nmi', 'verbose': True, 'sep': array([4, 2]), 'fwhm': array([ 7.,  7.,  7.]), 'smooth_vols': True, 'tol': array([ 0.02 ,  0.02 ,  0.02 ,  0.001,  0.001,  0.001]), 'params_init': array([ 0.,  0.,  0.,  0.,  0.,  0.]), 'bins': (256, 256)}>, cachedir='/home/elvis/Downloads/output_dir/sub-1/cache_dir/joblib')]: Computing func fit, argument hash 1d446957fd94c432db7e58d2a7cb23e7 in directory /home/elvis/Downloads/output_dir/sub-1/cache_dir/joblib/pyaffineprep/coreg/Coregister/fit/1d446957fd94c432db7e58d2a7cb23e7
________________________________________________________________________________
[Memory] Calling pyaffineprep.coreg.Coregister.fit...
fit('/home/elvis/mnt/32-bit-system/home/elvis/drago/storage/data/openfmri/bids/ds105/sub-1/anat/sub-1_T1w.nii.gz', 
'/home/elvis/mnt/32-bit-system/home/elvis/drago/storage/data/openfmri/bids/ds105/sub-1/func/sub-1_task-objectviewing_run-02_bold.nii.gz')
Loading /home/elvis/mnt/32-bit-system/home/elvis/drago/storage/data/openfmri/bids/ds105/sub-1/anat/sub-1_T1w.nii.gz...
	Computing min/max...
...done.
Loading /home/elvis/mnt/32-bit-system/home/elvis/drago/storage/data/openfmri/bids/ds105/sub-1/func/sub-1_task-objectviewing_run-02_bold.nii.gz...
	Computing min/max...
...done.

Running Powell gradient-less local optimization (pyramidal level = 4mm)...
0            0            0            0            0            0            |  -1.0566
0            0            0            0            0            0            |  -1.0566
0.4          0            0            0            0            0            |  -1.0568
1.047        0            0            0            0            0            |  -1.0569
0.891        0            0            0            0            0            |  -1.0569
2.094        0            0            0            0            0            |  -1.0565
1.047        0            0            0            0            0            |  -1.0569
1.447        0            0            0            0            0            |  -1.0568
0.8          0            0            0            0            0            |  -1.0569
1.152        0            0            0            0            0            |  -1.0569

```

Some unnecessarily fancy screenshots to impress absolutely nobody...
================================
![](https://github.com/dohmatob/pyaffineprep/blob/master/screenshots/screen0.png)
![](https://github.com/dohmatob/pyaffineprep/blob/master/screenshots/screen1.png)