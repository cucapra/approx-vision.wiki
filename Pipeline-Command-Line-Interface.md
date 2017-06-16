## Pipeline Command Line Interface

Pipeline CLI is an command line tool for converting images. Specifically, images are converted by processing the input images through predefined image processing pipelines. An image processing pipeline is a list of image processing stages. The following are a few examples of image processing stages:
+ Scale
+ Descale
+ GamutMap
+ etc. (for full list see `core/PipelineUtil.h`)

In other words, this CLI takes an input image, processes it through a list of image processing stages, and outputs the resulting image.

### Example

0. Run a docker container. Include both the input data and approx-vision repo as volumes

    `> docker run -v <path to datasets>:/datasets -v <path to approx-vision>:/approx-vision -it mbuckler/approx-vision /bin/bash`

1. Navigate to the CLI directory

    `> cd /approx-vision/pipelines/CLI`

2. Run a CLI example

    `python pipeline.py --build True --infile /approx-vision/pipelines/CLI/temp/example.png --outfile /approx-vision/pipelines/CLI/temp/output/output.png --version 12`

The example above specifies CLI to 
+ `--build True`: freshly build C++ source code
+ `--infile /approx-vision/pipelines/CLI/temp/example.png`: use this as input image file
+ `--outfile /approx-vision/pipelines/CLI/temp/output/output.png`: output resulting image to this file path
+ `--version 12`: use pipeline version 12 to convert input image file

### Usage

Run `python pipeline.py --help` to see the detailed usage of CLI. If options are not specified, the command line uses defaults which is set in `config/config.ini`

    usage: pipeline.py [-h] [--build BUILD] [--infile INFILE] [--outfile OUTFILE]
                   [--version VERSION] [--campath CAMPATH] [--wb WB]
                   [--ctrl CTRL]

    Runs Pipeline

    optional arguments:
      -h, --help         show this help message and exit
      --build BUILD      'True' to compile pipeline source files, otherwise set to
                     'False'
      --infile INFILE    Filepath to input image file
      --outfile OUTDIR   Filepath to output image file
      --version VERSION  Pipeline version to run
      --campath CAMPATH  Path to camera model
      --wb WB            White balance index
      --ctrl CTRL        Number of control points


### Creating/Editing Pipeline Version
In order to create or edit a pipeline, users can simply define or change pipeline versions in `config/config.ini`. This file lists full list of available pipeline stages that can be used to create a pipeline. The original list of pipeline stages reside in `core/PipelineUtil.h`. To define a new pipeline version, users can simply list pipeline stages deliminated by a single space.

* Note: Not all combinations of pipeline stages are supported for native compatibility issues.

### Using A Different Camera Model

Please see the [FAQ](https://github.com/cucapra/approx-vision/wiki/Getting-Started-FAQ) for information on adding a new camera model. The default for the CLI is the NikonD7000 which is defined under [approx-vision/cam_models/NikonD7000](https://github.com/cucapra/approx-vision/tree/master/cam_models/NikonD7000).