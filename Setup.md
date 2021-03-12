# Setup
## LGSVL
Actually installing LGSVL is optional.
For running the simulator it is enough to download the binary from the latest release ([Downloading and starting simulator](https://www.lgsvlsimulator.com/docs/getting-started/#downloading-and-starting-simulator)).
Simply running the simulator already allows attaching more vehicles and maps via the simulator web interface.
However, if you do not want to depend on a working internet connection or attach additional maps or vehicles, you have to build the simulator using the Unity editor ([Building and running from source](https://www.lgsvlsimulator.com/docs/getting-started/#building-and-running-from-source)).

## PythonAPI
In order to install the PythonAPI into a virtual environment of an interpreter:
1. Clone [lgsvl/PythonAPI](https://github.com/lgsvl/PythonAPI)
1. Enter the virtual environment
1. Change into the root directory of the cloned repository
1. Install the directory as Python package using `pip install -e .`

## Apollo
Setting up, running and connecting to Apollo requires Docker and the description at [https://github.com/lgsvl/apollo-5.0](https://github.com/lgsvl/apollo-5.0) is quite precise.
In case of problems installing the required NVidia docker for GPU acceleration [https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker) provides additional information.

However, DO NOT USE the deprecated `nvidia-docker` image.
After installing the GPU acceleration image, docker has eventually to be configured to actually use the GPUs ([https://docs.docker.com/engine/reference/commandline/run/#access-an-nvidia-gpu](https://docs.docker.com/engine/reference/commandline/run/#access-an-nvidia-gpu)).

For Arch users: It may be required to install [libnvidia-container-tools](https://aur.archlinux.org/packages/libnvidia-container-tools) as well as [nvidia-container-toolkit](https://aur.archlinux.org/packages/nvidia-container-toolkit/) from the AUR.
