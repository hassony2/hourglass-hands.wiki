
# Cmd Line

To adapt to my dataset, I changed the default options in the dataset

Otherwise most of my contribution was used to adapt mpii.lua to write tzionas.lua and synthetic.lua

To launch the training so as to produce the .h5 files necessary for the visualizations in hand-demo.ipynb use : 

```
th main.lua -expID test-run -trainBatch 2 -nEpochs 10 -saveHeatmaps -saveInput -finalPredictions
```

```
th main.lua -expID test-run -trainBatch 2 -trainIters 4000 -validBatch 2 -validIters 1000 -nEpochs 10 -saveHeatmaps -saveInput -finalPredictions
```

# Dataset

## Create symlink between data folder and repo data folder, in my case

`ln -s /sequoia/data1/yhasson/datasets/annots/ data/annots`