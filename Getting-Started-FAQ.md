## How do I convert an image (from JPEG to RAW)?

0. Clone this github repo into a location of your preference. It may take a little while since this repo contains large reference images.

    ssh: `> git clone git@github.com:cucapra/approx-vision.git`

    https: `> git clone https://github.com/cucapra/approx-vision.git`

1. If you haven't already, install Docker. See our Docker guide [here](https://github.com/cucapra/approx-vision/wiki/Docker-Usage).

2. Acquire the Docker approx-vision image:

    `> docker pull mbuckler/approx-vision`

3. Run a docker container. Include both the input data and approx-vision repo as volumes

    `> docker run -v <path to your image directory>:/datasets -v <path to your approx-vision clone>:/approx-vision -it mbuckler/approx-vision /bin/bash`

4. Navigate to the pipeline directory

    `> cd /approx-vision/pipelines/common`

5. Compile the pipeline version of your choice. If you want to convert from PNG to RAW, use version 1

    `> make version=1`

6. Halide only accepts PNG's as input. If your image is a JPEG or in some other image format, first convert it to PNG. 

    `> convert /datasets/your_image.jpeg /datasets/your_image.png`

7. Run the pipeline on your image. The result will be stored as `output.png` in the output path that you specified.

    `> ./pipeline_V1.o /datasets/your_image.png /desired/output/path/`

## How do I convert an entire dataset?

We have provided conversion scripts for CIFAR-10, VOC-2007, Middlebury Optical Flow, Middlebury Depth from Stereo, Strecha MVS, LFW, CASIA, and COCO. Instructions for how to use these scripts can be found [here](https://github.com/cucapra/approx-vision/wiki/Dataset-Conversion). If you would like to convert a dataset which we don't currently support you can write a new python scheduling script using the existing scripts in [approx-vision/pipelines](https://github.com/cucapra/approx-vision/tree/master/pipelines) as reference. An example using multi-thread parallelism can be seen in our [CASIA converter](https://github.com/cucapra/approx-vision/blob/master/pipelines/casia/sched.py).

## What do the pipeline version numbers correspond to?

Each pipeline version number corresponds to a specific conversion pipeline configuration. To find a mapping of which version number corresponds to which configuration see our list [here](https://github.com/cucapra/approx-vision/wiki/Pipeline-Versions).

## How do I create a new conversion pipeline?

You have two options for making a new pipeline. If you simply want to re-arrange pre-existing stages then you can use the convenient [Pipeline Command Line Interface](https://github.com/cucapra/approx-vision/wiki/Pipeline-Command-Line-Interface). If you want fine grained control of the pipeline code or want your pipeline to use a custom stage that you've added then you will want to make a new [Halide](http://halide-lang.org/) file for your pipeline in the [approx-vision/pipelines/common](https://github.com/cucapra/approx-vision/tree/master/pipelines/common) directory. This is relatively straightforward and an example of such a file is [pipeline_V1.cpp](https://github.com/cucapra/approx-vision/blob/master/pipelines/common/pipeline_V1.cpp) or any others in that directory. As long as you name your new pipeline as `pipeline_VXX.cpp` where the `XX` refers to your pipeline's version number, you will be able to compile your new pipeline in the [approx-vision/pipelines/common](https://github.com/cucapra/approx-vision/tree/master/pipelines/common) directory with `make version=XX`.

## How do I add a new pipeline stage?

Making a new stage is relatively painless! Simply add a [Halide](http://halide-lang.org/) function constructor with the behavior of your new stage to [pipe_stages.cpp](https://github.com/cucapra/approx-vision/blob/master/pipelines/common/pipe_stages.cpp), and also add that function to [pipe_stages.h](https://github.com/cucapra/approx-vision/blob/master/pipelines/common/pipe_stages.h). Two things to keep in mind: 1) You will be adding a Halide function constructor (not a Halide function) which returns a pointer to your actual function. This enables each pipeline to be a modular construction of these stages (otherwise each Halide function definition would need to explicitly state which pipeline stage was before it). 2) The input and output intensity range for all pipeline stages is 0-1, with the exception of scale (which converts from 0-255 to 0-1) and descale (which converts from 0-1 to 0-255)

It is also important to note that any new stages will unfortunately not be supported by the [Pipeline Command Line Interface](https://github.com/cucapra/approx-vision/wiki/Pipeline-Command-Line-Interface). This means that to use your new stage in a pipeline you will need to create a new pipeline version Halide file in [approx-vision/pipelines/common](https://github.com/cucapra/approx-vision/tree/master/pipelines/common). This is fairly straightforward however, and an example of such a file is [pipeline_V1.cpp](https://github.com/cucapra/approx-vision/blob/master/pipelines/common/pipeline_V1.cpp) or any others in that directory. 

If you absolutely must use your new stage in the command line interface, you can add it by editing [PipelineUtil.cpp](https://github.com/cucapra/approx-vision/blob/master/pipelines/CLI/core/PipelineUtil.cpp), [PipelineUtil.h](https://github.com/cucapra/approx-vision/blob/master/pipelines/CLI/core/PipelineUtil.h), and [Pipeline.cpp](https://github.com/cucapra/approx-vision/blob/master/pipelines/CLI/core/Pipeline.cpp). The files are well commented so you should be able to find your way. 

## How can I get a different camera model or learn a new camera model?

We use camera models for forward and reverse color transformations, gamut mapping, and tone mapping which have been kindly provided by [Dr. Michael Brown's group](http://www.comp.nus.edu.sg/~brown/). More such models, model format details, code to learn new models, and their accompanying paper can all be found [here](http://www.comp.nus.edu.sg/~brown/radiometric_calibration/). Once you download or train your new camera model, place it in [approx-vision/cam_models](https://github.com/cucapra/approx-vision/tree/master/cam_models) and update both [ImgPipeConfig.h](https://github.com/cucapra/approx-vision/blob/master/pipelines/common/ImgPipeConfig.h) and [config.ini](https://github.com/cucapra/approx-vision/blob/master/pipelines/CLI/config/config.ini).

## How do I run the vision benchmarks that you support?

See [here](https://github.com/cucapra/approx-vision/wiki/Vision-Benchmarks) for details.

## How do I use Docker?

For information on installation and usage see [here](https://github.com/cucapra/approx-vision/wiki/Docker-Usage). For some notes about Docker and why we chose to use it see [here](http://www.markbuckler.com/post/docker-use/).
