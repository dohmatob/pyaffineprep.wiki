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

Some unnecessarily fancy screenshots to impress absolutely nobody...
================================
![](https://github.com/dohmatob/pyaffineprep/blob/master/screenshots/screen0.png)
![](https://github.com/dohmatob/pyaffineprep/blob/master/screenshots/screen1.png)