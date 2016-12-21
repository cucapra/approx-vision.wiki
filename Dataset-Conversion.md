Using any of the dataset converters requires the use of the mbuckler/approx-vision Docker image. For instructions on how to install and use docker see [Docker Usage](https://github.com/cucapra/approx-vision/wiki/Docker-Usage).

Input version refers to the version of the data which will be taken as input by the pipeline converter, and output version refers to the pipeline version that will be used to do the conversion. For a list of the available pipeline versions and their correct inputs, see the [pipeline versions](https://github.com/cucapra/approx-vision/wiki/Pipeline-Versions) page.

1. Acquire the docker image:

  `> docker pull mbuckler/approx-vision`

2. Run a docker container. Include both the input data and approx-vision repo as volumes

  `> docker run -v <path to datasets>:/datasets -v <path to approx-vision>:/approx-vision -it mbuckler/approx-vision /bin/bash`

3. Navigate to the directory associated with the dataset you are converting

  `> cd /approx-vision/pipelines/<dataset>`

4. Follow dataset specific instructions below: 

## CIFAR-10

Edit sched.py to choose which pipeline versions to run. Each will be executed one after the other, using 6 threads for each. To run:

`> python sched.py`

## High Res CIFAR-10

## COCO-2014

COCO takes a long time to convert, and as such the script provided will only convert one pipeline version at a time. To run:

`> python coco-sched-convert.py <input version number> <output version number> <number of threads>`

## Middlebury-opt-flow

Same as CIFAR-10, but single threaded

## Middlebury-stereo

Same as CIFAR-10, but single threaded

## Strecha-mvs

Same as CIFAR-10, but single threaded

## VOC-2007

Same as COCO-2014, but using `voc-2007-converter.py`