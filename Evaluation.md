## Accuracy

The network is trained with intermediate supervision, and more specifically with MSE on all the intermediary and final heatmap estimates.

The PCK is then computed on the heatmaps.

The prediction are taken to be the max of the heatmap activations.

First the distance between the prediction and the ground truth are computed.

This distance is normalized by opt.outputRes/10 (which means that each distance is divided by the size of the heatmap/10, in this case 6.4)

Then, the pck is computed for thresholds from 0.05 to 0.5 (for 0.1, we will have the percentage of joints that are at a distance smaller then 0.1 times a 10th of the heatmap image (which is 64*64)), so joints for which the error is lower then 0.64 pixels for the first threshold and up to 3.28 for the highest threshold.

## Predictions

getPreds returns 5 columns : 
- the first two are the joint predictions in the original image space
- the third and fourth are the joint predictions in the heatmap space
- the last gives a confidence score for the prediction