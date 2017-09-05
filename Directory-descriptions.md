Essentially the workflow does as of now require three directories to be hard-coded into the scripts. 

* <<**working_dir**>>: This directory specifies where the intermediate files from the workflow will be saved. Inputs, outputs, reports, etc.
* <<**output_dir**>>: This directory specifies where the DataSink interface will collect the outputs. In general it is specified to assure that only the most necessary files will be collected in one folder.
* <<**input_dir**>>: This directory specifies where the input images (t1, flair, swi, etc) per individual (integer numbered) is located. The names of the files should be ensured to be in correspondence with the code. As such it might be necessary to execute a name changing routine before applying this workflow.


On a later level these options may be possible to provide directly into another function which wraps the current python scripts.