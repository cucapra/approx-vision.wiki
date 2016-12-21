Using any of the vision benchmarks requires the use of a Docker image. For instructions on how to install and use docker see [Docker Usage](https://github.com/cucapra/approx-vision/wiki/Docker-Usage).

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

Link whichever version you are using

`rm -rf data/VOCdevkit2007/VOC2007`

`rm -rf data/VOCdevkit2007`     

`ln -s /datasets/voc-2007 data/VOCdevkit2007`

`ln -s /datasets/voc-2007/v1 data/VOCdevkit2007/VOC2007`

Train

`./experiments/scripts/faster_rcnn_alt_opt.sh 0 VGG_CNN_M_1024 pascal_voc --set EXP_DIR foobar RNG_SEED 42`

## OpenFace

OpenFace is separated into two steps, one for training (on the casia dataset) and one for testing (on the LFW dataset). First start by opening the docker image

`nvidia-docker run 
-v ~/datasets/:/datasets 
-it mbuckler/openface /bin/bash`

### Training

### Testing


## DeepMask

`nvidia-docker run -v ~/datasets/:/datasets -v ~/models/deepmask:/root/deepmask-repo/pretrained/ -it mbuckler/deepmask /bin/bash`

Link to the version you want to use

`rm -rf data; ln -s /datasets/coco-2014/v0/ data`

Run training

NOTE: Currently cant reload model without reloading training parameters as well. Requires hacking the train.lua script

`time th train.lua -nthreads 6 -reload /root/deepmask-repo/pretrained/deepmask/ -batch 16 -maxload 500 -testmaxload 100 -maxepoch 100`

