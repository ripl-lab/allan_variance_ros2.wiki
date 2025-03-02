# Running OpenVINS

## Prerequisites

- Completed the IMU calibration with allan_variance_ros2 following the instructions in this [Allan Variance ROS2](Home)
- Completed the Kalibr camera calibration following the instructions in the [Kalibr Camera IMU Calibration](Kalibr-Camera-IMU-Calibration)

## Running OpenVINS

These instructions are based on the [OpenVINS](https://docs.openvins.com/getting-started.html) guide.

### Step 1: Create the OpenVINS Workspace in a Docker Container

The following guide: https://docs.openvins.com/dev-docker.html
* Requires docker dependencies installed on local system, guide includes instructions on this

```bash
# Create a workspace directory on the local
mkdir -p ~/workspace/catkin_ws_ov/src
cd ~/workspace/catkin_ws_ov/src
# Clone the open_vins repository
git clone https://github.com/rpng/open_vins.git
cd open_vins
# Build the docker image
export VERSION=ros2_22_04 # which docker file version you want (ROS1 vs ROS2 and ubuntu version)
docker build -t ov_$VERSION -f Dockerfile_$VERSION .
```

### Step 2: Run the Docker Container

On your local system, add the following to your `.bashrc` file for convenience, replacing DOCKER_CATKINWS and DOCKER_DATASETS with the appropriate paths on your local system:
```bash
vi ~/.bashrc # add to the bashrc file
xhost + &> /dev/null
export DOCKER_CATKINWS=/home/username/workspace/catkin_ws_ov
export DOCKER_DATASETS=/home/username/datasets
alias ov_docker="docker run -it --net=host --gpus all \
    --env=\"NVIDIA_DRIVER_CAPABILITIES=all\" --env=\"DISPLAY\" \
    --env=\"QT_X11_NO_MITSHM=1\" --volume=\"/tmp/.X11-unix:/tmp/.X11-unix:rw\" \
    --mount type=bind,source=$DOCKER_CATKINWS,target=/catkin_ws \
    --mount type=bind,source=$DOCKER_DATASETS,target=/datasets $1"
```

Then save and exit the file.

If you have an Nvidia GPU, the docker container will require the nvidia-container-toolkit to be installed to run rviz, follow the instructions at: https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html, included below:

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg \
  && curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
    sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
    sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit

sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

Then to try the container, run:

```bash
source ~/.bashrc # after you save and exit

# Run rviz
ov_docker ov_ros2_22_04 ros2 run rviz2 rviz2 -d /catkin_ws/src/open_vins/ov_msckf/launch/display_ros2.rviz

# Open a bash shell into the container
ov_docker ov_ros2_22_04 bash
cd catkin_ws

# Build and source the workspace
export MAKEFLAGS="-j 2"
colcon build --event-handlers console_cohesion+
source install/setup.bash

# Run the simulation
ros2 run ov_eval plot_trajectories none src/open_vins/ov_data/sim/udel_gore.txt
ros2 run ov_msckf run_simulation src/open_vins/config/rpng_sim/estimator_config.yaml
```

### Step 3: Run the OpenVINS MSCKF Estimator

Source: https://docs.openvins.com/gs-tutorial.html

Multi-state Constraint Kalman Filter (MSCKF): https://docs.openvins.com/namespaceov__msckf.html

Example ros2 bag for https://projects.asl.ethz.ch/datasets/doku.php?id=kmavvisualinertialdatasets: [Link](https://drive.google.com/file/d/1LFrdiMU6UBjtFfXPHzjJ4L7iDIXcdhvh/view)

Required files:
These files need to be placed in `src/open_vins/ov_msckf/config/<config_name>` where the `config_name` is a unique folder name for your config files:
- `estimator_config.yaml` - Contains OpenVINS specific configuration files. Each of these can be overridden in the launch file.
    - The launch file is `src/open_vins/ov_msckf/launch/subscribe.launch.py`
    - This can be copied from an existing config folder and modified
    - In this file, we can set the number of cameras, window initialisation time etc
- `kalibr_imu_chain.yaml` - IMU noise parameters and topic information based on the sensor in the dataset. This should be the same as Kalibr's (see IMU Noise Calibration (Offline)).
    - This is one of the yaml files obtained from the camera imu calibration. Copy specific values into this file while maintaining the same format as the examples. The following are the mappings of values from the *calibration-results-imucam.txt file:
        - `C_gyro_i` -> `R_IMUtoGYRO`
        - `accelerometers: M` -> `Ta`
        - `gyroscopes: M` -> `Tw`
        - `gyroscopes: A` -> `Tg`
    - Note that `%YAML:1.0` needs to be at the top of the file
- `kalibr_imucam_chain.yaml` - Camera to IMU transformation and camera intrinsics. This should be the same as Kalibr's (see Camera Intrinsic Calibration (Offline)).
    - This is the other yaml file obtained from the camera imu calibration, copy this file directly
    - Note that `%YAML:1.0` needs to be at the top of the file as in the existing config examples

For running the node in ros2, use the `src/open_vins/ov_msckf/launch/subscribe.launch.py` file which will pick up configs in the `src/open_vins/ov_msckf/config/` directory. To this file, we can pass the config parameter for the name of the config folder and pass the max_cameras:=1 flag to run monocular estimation (one camera only).


```bash
# Run rviz in one terminal to view results
ov_docker ov_ros2_22_04 ros2 run rviz2 rviz2 -d /catkin_ws/src/open_vins/ov_msckf/launch/display_ros2.rviz

# Run the node in another terminal
ov_docker ov_ros2_22_04 bash
cd catkin_ws
export MAKEFLAGS="-j 2"
colcon build --event-handlers console_cohesion+
source install/setup.bash
ros2 launch ov_msckf subscribe.launch.py config:=<config_name>
ros2 bag play V1_01_easy # replace with bag/mcap file of data
```
