# Training visualization


You can visualize the training of your network using the src/misc/monitor_experiments.py script.

I have adapted it so that the dataset name is not hardcoded (before, hard-coded for mpii)

## Usage

from src/misc folder, launch

`python2 monitor_experiments.py synthetic test-run 0`

This will monitor the test-run experiment launched for the synthetic dataset (read the logs stored in exp/synthetic/test-run)

## Visualization when training on server

On local machine

`xhost +`

connect to remote by using

`ssh -AX sequoia`

