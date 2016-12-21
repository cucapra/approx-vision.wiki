Using any of the dataset converters requires the use of the mbuckler/approx-vision Docker image and to clone this git repo. For instructions on how to install and use docker see [Docker Usage](https://github.com/cucapra/approx-vision/wiki/Docker-Usage).

Input version refers to the version of the data which will be taken as input by the pipeline converter, and output version refers to the pipeline version that will be used to do the conversion. For a list of the available pipeline versions and their correct inputs, see the [pipeline versions](https://github.com/cucapra/approx-vision/wiki/Pipeline-Versions) page.

0. Clone this github repo into a location of your preference

1. Acquire the docker image:

  `> docker pull mbuckler/approx-vision`

2. Run a docker container. Include both the input data and approx-vision repo as volumes

  `> docker run -v <path to datasets>:/datasets -v <path to approx-vision>:/approx-vision -it mbuckler/approx-vision /bin/bash`

3. Navigate to the directory associated with the dataset you are converting

  `> cd /approx-vision/pipelines/<dataset>`

4. Edit `sched.py`

  Each dataset uses `sched.py` as a scheduling script for the specific dataset. The scheduling script is for running multiple pipelines one after another. Most scheduling scripts allow you to choose the number of threads which are spawned, but the low res CIFAR-10 conversion script will always use 6 threads. 

  Another difference about CIFAR-10 is that there is both a low resolution and a high resolution version. The "low resolution" version is the standard unchanged CIFAR-10 dataset. The high resolution dataset is distinct, and is described after this section. To run the normal CIFAR-10 dataset conversion, use `sched-low-res.py`.

  To choose which pipelines to run edit `vers_to_run` and to choose which data to run these pipelines on, edit `in_vers`. Most pipelines use virgin data (Version 0) and so `in_vers` will usually have a 0 for every `vers_to_run`, but this is not always the case. See the benchmark spreadsheet for details on which input is needed for which pipeline version.

5. Run the scheduling script

  `python sched.py`

## High Res CIFAR-10

The high resolution CIFAR-10 dataset is a subset of the ImageNet dataset for the 10 classes used in CIFAR-10. Because it is a distinctly different dataset it has a separate conversion and scheduling script, but it is also in the `approx-vision/pipelines/cifar-10` directory. To convert the high-res CIFAR-10, edit and run `sched-hi-res.py` as you would for any other scheduling script and run it.

Once the high resolution dataset has been converted, it can be further converted from high resolution to low resolution. To do this, use the `hi-low-converter.py` script. Edit it to point to its input and output directory, and it will run the conversion. This script uses OpenCV to scale the input high resolution images to be 32x32, and then writes the six binary files needed as input for all CIFAR-10 networks. For more information about the binary file format, see the Binary Version section within the Dataset layout section at this link: [CIFAR-10 Dataset Official](https://www.cs.toronto.edu/~kriz/cifar.html)

## CASIA and LFW for OpenFace

The data stored within v0 for casia and LFW has been converted by the following processes for face alignment:

[CASIA preprocess] (https://cmusatyalab.github.io/openface/training-new-models/)

[LFW preprocess] (https://cmusatyalab.github.io/openface/models-and-accuracies/#running-the-lfw-experiment)

If you already have version 0 you can use the directions as you see them here on this wiki, but if you have downloaded CASIA and LFW from the original websites then you will need to do this pre-processing first.