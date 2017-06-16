To enable application portability this project uses Docker for package management. Docker can be installed on Linux, Mac, and Windows but this documentation is generally focused on Linux systems as our development platform is Ubuntu 14.04.

If you only need to do only dataset conversion and/or run the non deep learning benchmarks (optical flow, stereo matching, and structure from motion) then you will only need standard Docker. 

1) Install Docker

    General instructions can be found [here](https://docs.docker.com/engine/installation/)

    For instructions specific to Ubuntu 16.04 see [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04)

2) Add your user name to the docker group. Note that this means that you are giving your user account unlimited sudo access ([see here](https://fosterelli.co/privilege-escalation-via-docker.html)). If you skip this step you will need to use sudo every time you use docker and all files produced by your docker images will be owned by root. Do _not_ use docker.io as it will not work with NVIDIA docker (the next step)

    2.a) Add the docker group

        > sudo groupadd docker

    2.b) Add the connected user to the docker group

        > sudo gpasswd -a ${USER} docker

    2.c) Restart the docker daemon

        > sudo service docker restart

    2.d) Log out from your account and then log in again

3) If you want to run our supported deep learning benchmarks you will also need an NVIDIA GPU, NVIDIA GPU drivers, and NVIDIA Docker. If you do not need to run these benchmarks you can safely skip this step. All benchmarks use CUDA 7.5, so as long as your drivers meet requirements for CUDA 7.5 you should be fine. Installation instructions for NVIDIA Docker can be found [here](https://github.com/NVIDIA/nvidia-docker), and a guide for how to install NVIDIA drivers on a Linux system can be found [here](http://www.markbuckler.com/post/install-cuda/).

4) Pull whatever image you require. This is based on what task you would like to do. See the section of the wiki on that task for which image you need. Below is an example for the mbuckler/approx-vision image for dataset conversion.

    `> docker pull mbuckler/approx-vision`

5) Rebuilding docker images

    You should not need to rebuild images, and it is not recommended. If you must do so, the Dockerfiles can be found in the [approx-vision/docker](https://github.com/cucapra/approx-vision/tree/master/docker) directory within this repo.

6) If you find yourself with questions outside of our specific use case then see their website for broader documentation

    [https://docs.docker.com/](https://docs.docker.com/)