To enable application portability this project uses Docker for package management. Docker can be installed on Linux, Mac, and Windows but this documentation is generally focused on Linux systems as our development platform is Ubuntu 14.04.

If you only need to do only dataset conversion and/or run the non deep learning benchmarks (optical flow, stereo matching, and structure from motion) then you will only need standard Docker. 

1) Install Docker

    General instructions: [https://docs.docker.com/engine/installation/](https://docs.docker.com/engine/installation/)

    For Ubuntu 16.04: [https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04)

2) Add your user name to the docker group. Note that this means that you are giving your user account unlimited sudo access ([see here](https://fosterelli.co/privilege-escalation-via-docker.html)). If you skip this step you will need to use sudo every time you use docker and all files produced by your docker images will be owned by root. Do _not_ use docker.io as it will not work with NVIDIA docker (the next step)

    2.a) Add the docker group

        `sudo groupadd docker`

    2.b) Add the connected user to the docker group

        `sudo gpasswd -a ${USER} docker`

    2.c) Restart the docker daemon

        `sudo service docker restart`

2.d) Log out from your account and then log in again

For the deep learning benchmarks you will need to also use the NVIDIA specialized docker. If you do not need to run these benchmarks you can safely skip this step. Note that you will also need to install the correct NVIDIA drivers for your GPU. All benchmarks use CUDA 7.5, so as long as your drivers meet requirements for CUDA 7.5 (no need to actually install CUDA 7.5) you should be fine.

3) Install NVIDIA Docker

[https://github.com/NVIDIA/nvidia-docker](https://github.com/NVIDIA/nvidia-docker)

4) Pull whatever image you require. This is based on what task you would like to do. See the section of the wiki on that task for which image you need. Below is an example for the mbuckler/approx-vision image for dataset conversion.

`> docker pull mbuckler/approx-vision`

5) Rebuilding docker images

You should not need to rebuild images, and it is not recommended. If you must do so, the Dockerfiles can be found in the approx-vision/docker folder within this repo.

6) If you find yourself with questions outside of our specific use case then see their website for broader documentation

[https://docs.docker.com/](https://docs.docker.com/)