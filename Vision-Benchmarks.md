Each vision benchmark comes with its own Docker image. For instructions on how to install and use Docker see [Docker Usage](https://github.com/cucapra/approx-vision/wiki/Docker-Usage).

The directory structure expected in your dataset directory is as shown below. Each original dataset (the one you've downloaded and hasn't been converted) is placed in v0, and all other version directories are created by running the conversion scripts explained below.

```
datasets/
| casia/
| | v0/
| | v1/
| | more versions...
| cifar-10/
| | v0/
| | v1/
| | more versions...
| more datasets...
```

## LeNet

`nvidia-docker run 
-v ~/datasets/:/datasets 
-it mbuckler/lenet /bin/bash`

Edit script for versions to run

`vim run-lenet.py`

Run script

`python run-lenet.py`

## ResNet

`nvidia-docker run 
-v ~/datasets:/datasets 
-ti mbuckler/resnet /bin/bash`

Edit script for versions to run and length of network (default is 20)

`vim run-resnet-cifar10.py`

Run script

`python run-resnet-cifar10.py`

## Farneback Optical Flow

`docker run 
-v ~/datasets:/datasets 
-v ~/workspace/approx-vision:/approx-vision 
-it mbuckler/approx-vision /bin/bash`

`cd /approx-vision/CVbenchmarks/OpticalFlow`

`vim sched.py`

`python sched.py`

## Stereo SGBM

`docker run 
-v ~/datasets:/datasets 
-v ~/workspace/approx-vision:/approx-vision 
-it mbuckler/approx-vision /bin/bash`

`cd /approx-vision/CVbenchmarks/Stereo`

`vim sched.py`

`python sched.py`

## OpenMVG

`docker run 
-v ~/datasets:/datasets 
-it mbuckler/open-mvg /bin/bash`

`python EvaluationLauncher.py /opt/open-mvg/ /datasets/strecha-mvs/v0 out/`

`vim sched.py`

`python sched.py`

## Faster RCNN

`nvidia-docker run 
-v ~/datasets/:/datasets 
-it mbuckler/faster-rcnn /bin/bash`

Use sched.py or...

Link whichever version you are using

`rm -rf data/VOCdevkit2007/VOC2007`

`rm -rf data/VOCdevkit2007`     

`ln -s /datasets/voc-2007 data/VOCdevkit2007`

`ln -s /datasets/voc-2007/v1 data/VOCdevkit2007/VOC2007`

Train

`./experiments/scripts/faster_rcnn_alt_opt.sh 0 VGG_CNN_M_1024 pascal_voc --set EXP_DIR foobar RNG_SEED 42`

## OpenFace

OpenFace is separated into two steps, one for training (on the casia dataset) and one for testing (on the LFW dataset). Ensure that you have both datasets converted to the version that you will be training and testing on. If you wish to automatically train and test then use the docker image and edit `sched.py`. Otherwise follow the specific Training and Testing directions below.

`nvidia-docker run 
-v ~/datasets/:/datasets 
-it mbuckler/open-face-cuda /bin/bash`

### Training

1. Remove any caches which were made by previous training or testing steps. Note that this step depends on which version to are running with, so the line below must be modified to fit this.

  `rm /datasets/lfw/v0/cache.t7; rm /datasets/casia/v0/cache.t7;`

2. Move to the training directory

  `cd ~/openface/training`

3. Run training on the casia dataset version of your choice. Remember to edit the below command before executing.

  `th main.lua -data /datasets/casia/v0 -nGPU 1 -nDonkeys 8 -epochSize 200 -peoplePerBatch 10 -imagesPerPerson 10`

### Testing

Note: this LFW experiment is taken from [this link] (https://cmusatyalab.github.io/openface/models-and-accuracies/)

1. Remove any caches which were made by previous training or testing steps. Note that this step depends on which version to are running with, so the line below must be modified to fit this.

  `rm /datasets/lfw/v0/cache.t7; rm /datasets/casia/v0/cache.t7;`

2. Move to the top directory

  `cd ~/openface`

3. Generate representations with the new network. Note that the below command needs to be edited based on which version of lfw you will be testing.

  `./batch-represent/main.lua -outDir evaluation/experiment0.reps -model <path-to-your-network> -data /datasets/lfw/v0`

4. Move to the evaluation directory

  `cd ~/openface/evaluation`

5. Generate the ROC curve and the LFW accuracy

  `./lfw.py experiment0 experiment0.reps`

## DeepMask

`nvidia-docker run -v ~/datasets/:/datasets -v ~/models/deepmask:/root/deepmask-repo/pretrained/ -it mbuckler/deepmask /bin/bash`

Link to the version you want to use

`rm -rf data; ln -s /datasets/coco-2014/v0/ data`

Run training

NOTE: Currently cant reload model without reloading training parameters as well. Requires hacking the train.lua script

`time th train.lua -nthreads 6 -reload /root/deepmask-repo/pretrained/deepmask/ -batch 16 -maxload 500 -testmaxload 100 -maxepoch 100`

