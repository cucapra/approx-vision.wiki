Using any of the dataset converters requires the use of the mbuckler/approx-vision Docker image and to clone this git repo. For instructions on how to install and use docker see [Docker Usage](https://github.com/cucapra/approx-vision/wiki/Docker-Usage).

Input version refers to the version of the data which will be taken as input by the pipeline converter, and output version refers to the pipeline version that will be used to do the conversion. For a list of the available pipeline versions and their correct inputs, see the [pipeline versions](https://github.com/cucapra/approx-vision/wiki/Pipeline-Versions) page.

0. Clone this github repo into a location of your preference

1. Acquire the docker image:

  `> docker pull mbuckler/approx-vision`

2. Run a docker container. Include both the input data and approx-vision repo as volumes

  `> docker run -v <path to datasets>:/datasets -v <path to approx-vision>:/approx-vision -it mbuckler/approx-vision /bin/bash`

3. Navigate to the directory associated with the dataset you are converting

  `> cd /approx-vision/pipelines/<dataset>`

4. Edit the scheduling script for the specific dataset. The scheduling script is for running multiple pipelines one after another. Most scheduling scripts allow you to choose the number of threads which are spawned, but the low res CIFAR-10 conversion script will always use 6 threads. The name for the scheduling script for each is shown below.

| Dataset  | Scheduling Script |
|:---------|:------------------|
| CIFAR-10 | |
| Middlebury Optical Flow | |
| Middlebury Stereo | |
| Strecha MVS | |
| VOC-2007 | |
| CASIA | |
| LFW | |
| COCO | |
[Table 1]

To choose which pipelines to run edit `vers_to_run` and to choose which data to run these pipelines on, edit `in_vers`. Most pipelines use virgin data (Version 0) and so `in_vers` will usually have a 0 for every `vers_to_run`, but this is not always the case. See the bechmark spreadsheet for details on which input is needed for which pipeline version.

5. Run the scheduling script

## High Res CIFAR-10

