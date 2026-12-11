# Kibbo4ASE: Kibo-RPC Development Environment Setup

A step-by-step guide to installing everything needed to develop and test programs for the **7th Kibo Robot Programming Challenge (Kibo-RPC)** on JAXA's **Int-Ball2 simulator**.

> Follow the steps in order. Each step ends with a **✅ Check** so you know it worked before moving on.

---

## Contents

1. [How the setup fits together](#1-how-the-setup-fits-together)
2. [What you need](#2-what-you-need)
3. [Step 1: Get an Ubuntu 24.04 machine](#3-step-1-get-an-ubuntu-2404-machine)
4. [Step 2: Prepare Ubuntu](#4-step-2-prepare-ubuntu)
5. [Step 3: Install Docker](#5-step-3-install-docker)
6. [Step 4: Download the Int-Ball2 simulator](#6-step-4-download-the-int-ball2-simulator)
7. [Step 5: Build the simulator image](#7-step-5-build-the-simulator-image)
8. [Step 6: Add and build your program](#8-step-6-add-and-build-your-program)
9. [Step 7: Build the user program image](#9-step-7-build-the-user-program-image)
10. [Step 8: Start the simulator](#10-step-8-start-the-simulator)
11. [Everyday workflow](#11-everyday-workflow)
12. [Version rules for your code](#12-version-rules-for-your-code)
13. [Troubleshooting](#13-troubleshooting)
14. [Command cheat sheet](#14-command-cheat-sheet)
15. [Official links](#15-official-links)

---

## 1. How the setup fits together

The Int-Ball2 software only runs on **Ubuntu 18.04 with ROS Melodic**, which is too old to install directly on a modern computer. JAXA solves this with **Docker**: the old Ubuntu 18.04 system runs inside containers, on top of a modern **Ubuntu 24.04**.

```
Your computer (Windows / Linux / macOS)
└── Ubuntu 24.04  (WSL2, a virtual machine, or a real install)
    └── Docker
        ├── ib2_simulator container   Ubuntu 18.04 + ROS Melodic + Gazebo + GSE (ground control GUI)
        └── ib2_user container        runs YOUR program and flies Int-Ball2 in the simulator
```

- **Simulator container (`ib2_simulator`)**: the 3D ISS/Kibo world (Gazebo and RViz) and the **GSE**, the ground station GUI used to start and stop your program.
- **User program container (`ib2_user`)**: started by the GSE; it runs your ROS package from `ib2_user_ws/src/user/`.
- Windows appear on your screen through **X11** (or **WSLg** on Windows).

JAXA tested this on **Windows 11 + WSL2 (Ubuntu 24.04)**. It also works on Ubuntu 24.04 in a virtual machine or installed directly.

---

## 2. What you need

| Item | Minimum | Recommended |
|---|---|---|
| CPU | 4 cores, 64-bit **x86** (Intel/AMD) | 6–8 cores |
| RAM | 8 GB | 16 GB |
| Free disk space | 60 GB | 100 GB |
| Internet | Needed for the downloads (several GB) | A stable connection; the first build downloads a lot |
| Qt account | Free, **required** for the image build | Sign up at <https://login.qt.io/login> |
| GitHub account | Optional | Useful for working in this repo |

> ⚠️ **Apple Silicon Macs (M1/M2/M3) and other ARM machines are not supported.** The Qt installer used by the simulator is x86 only, and JAXA does not support Macs.

> 💡 **Slow internet?** Use `wget -c` (or a download manager) for big files so you can resume an interrupted download instead of starting over.

---

## 3. Step 1: Get an Ubuntu 24.04 machine

Pick **one** option.

### Option A: Windows 10/11 with WSL2 (JAXA's tested setup)

1. Open **PowerShell as Administrator** and run:
   ```powershell
   wsl --install -d Ubuntu-24.04
   ```
2. Restart when asked. After the restart, Ubuntu opens and asks you to create a **username** and **password**. Remember the password; `sudo` asks for it.
3. Make sure you are on WSL **2**:
   ```powershell
   wsl -l -v
   ```
   The `VERSION` column must show `2`. If it shows `1`, run `wsl --set-version Ubuntu-24.04 2`.
4. Update WSL so the graphics support (WSLg) is current:
   ```powershell
   wsl --update
   ```

✅ **Check:** open the "Ubuntu 24.04" app from the Start menu and you get a Linux terminal.

### Option B: A virtual machine (Linux host or any PC)

**1. Download the Ubuntu 24.04 Desktop ISO** (about 6 GB) from <https://ubuntu.com/download/desktop>:
```bash
mkdir -p ~/VMs/kibo && cd ~/VMs/kibo
wget -c https://releases.ubuntu.com/24.04/ubuntu-24.04.5.1-desktop-amd64.iso
```
(If the file name has changed, copy the current link from the download page.)

**2. Install a hypervisor.**

- **Linux with virt-manager (KVM)**, the fastest option on Linux:
  ```bash
  # Arch Linux
  sudo pacman -S virt-manager qemu-full libvirt dnsmasq
  sudo systemctl enable --now libvirtd
  sudo usermod -aG libvirt $USER        # log out and back in afterwards

  # Ubuntu / Debian host
  sudo apt install virt-manager qemu-kvm libvirt-daemon-system
  sudo usermod -aG libvirt $USER
  ```
- **Windows or macOS (Intel)**: install **VirtualBox** from <https://www.virtualbox.org/> or VMware Workstation Player.

**3. Create the VM** with these settings:

| Setting | Value |
|---|---|
| OS type | Ubuntu 24.04 (Linux, 64-bit) |
| CPUs | 4 or more |
| Memory | 8192 MB or more |
| Disk | 80 GB or more (dynamically allocated is fine) |
| Display (virt-manager) | Video model **Virtio**, with **3D acceleration** turned on if your host GPU supports it |
| Display (VirtualBox) | Graphics controller **VMSVGA**, 128 MB video memory, **Enable 3D Acceleration** ticked |
| Network | NAT (default) |

In **virt-manager**: *File → New Virtual Machine → Local install media*, choose the ISO, set memory and CPUs, create the disk, and tick **Customize configuration before install** to set the display options.

**4. Install Ubuntu** from the ISO: choose *Install Ubuntu*, a normal installation, and *Erase disk and install Ubuntu* (this only erases the **virtual** disk). Create your username and password.

**5. Install the guest tools** after the first boot, for screen resizing and clipboard sharing:
```bash
# virt-manager / KVM guests
sudo apt install -y spice-vdagent qemu-guest-agent
# VirtualBox guests: Devices → Insert Guest Additions CD image, then run the installer from the CD
```

✅ **Check:** the VM boots to the Ubuntu desktop and you can open a terminal (`Ctrl + Alt + T`).

### Option C: Ubuntu 24.04 installed directly on a PC

Install Ubuntu 24.04 Desktop from a USB stick (see <https://ubuntu.com/tutorials/install-ubuntu-desktop>), then continue with Step 2.

---

## 4. Step 2: Prepare Ubuntu

Run everything below **inside Ubuntu 24.04** (the WSL terminal or the VM's terminal).

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl wget ca-certificates gnupg lsb-release x11-xserver-utils
```

`x11-xserver-utils` provides `xhost`, which lets Docker containers open windows on your screen.

✅ **Check:**
```bash
lsb_release -d     # should print: Ubuntu 24.04.x LTS
git --version
```

---

## 5. Step 3: Install Docker

Install **Docker Engine** and the **Docker Compose** plugin from Docker's official repository. Don't use the old `docker.io` package or the Snap version.

```bash
# 1. Remove any old or conflicting packages (safe even if none are installed)
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
  sudo apt-get remove -y $pkg
done

# 2. Add Docker's signing key
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 3. Add the Docker repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 4. Install Docker
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 5. Let your user run Docker without sudo
sudo usermod -aG docker $USER
```

**Log out and log back in** (or restart the VM; on WSL run `wsl --shutdown` in PowerShell and reopen Ubuntu) so the group change takes effect.

> On **WSL2**, if `docker` says the daemon isn't running, start it with `sudo service docker start`. With systemd enabled (the default on Ubuntu 24.04 WSL), it starts automatically.

✅ **Check:**
```bash
docker run --rm hello-world      # prints "Hello from Docker!"
docker compose version           # prints "Docker Compose version v2.x"
```

---

## 6. Step 4: Download the Int-Ball2 simulator

JAXA's Docker setup lives in the **melodic** branch of `int-ball2_simulator_docker`. Clone it into your **home folder**, so the path is `~/int-ball2_simulator_docker`:

```bash
cd ~
git clone -b melodic https://github.com/jaxa/int-ball2_simulator_docker.git
cd int-ball2_simulator_docker
mkdir -p shared_data_sim
```

`shared_data_sim/` is a folder shared between your machine and the simulator container (for logs and data).

**Set your user ID.** The `.env` file in this folder sets `UID=1000`, which is the first user on most Ubuntu installs. Check yours:
```bash
id -u
```
If it prints something other than `1000`, edit `.env` and change the number to match.

✅ **Check:**
```bash
ls ~/int-ball2_simulator_docker
# Dockerfile  Dockerfile_ARM  README.md  docker-compose.yml  ib2_user_ws  init-container.sh  shared_data_sim
```

---

## 7. Step 5: Build the simulator image

This builds the Ubuntu 18.04 + ROS Melodic + Gazebo + Qt + GSE image. **Expect 60 minutes or more** on the first build. It needs your **Qt account** email and password, because the build installs Qt 5.12.3 automatically.

```bash
cd ~/int-ball2_simulator_docker
docker build \
  --build-arg HOST_USER_PATH="$(pwd)" \
  --build-arg QT_EMAIL='your.email@example.com' \
  --build-arg QT_PASSWORD='your_qt_password' \
  -t ib2_simulator:latest .
```

Replace `your.email@example.com` and `your_qt_password` with your Qt account details. Keep the single quotes, especially if your password contains symbols.

> 🔒 Your Qt password ends up in your shell history. Afterwards, run `history -d $(history 1 | awk '{print $1}')` straight after the build, or clear the history with `history -c`. Never commit it to this repo.

### Alternative: pull JAXA's prebuilt image (no build, but strict conditions)

```bash
docker pull ghcr.io/jaxa/ib2_simulator:latest
docker tag ghcr.io/jaxa/ib2_simulator:latest ib2_simulator:latest
```

⚠️ The prebuilt image only works unchanged if your Ubuntu **username is `nvidia`** and the folder is **`~/int-ball2_simulator_docker`**. Everyone else should build the image themselves (above).

✅ **Check:**
```bash
docker images | grep ib2_simulator
# ib2_simulator   latest   ...   ...   ~several GB
```

---

## 8. Step 6: Add and build your program

Your program is a **ROS package** placed in:

```
~/int-ball2_simulator_docker/ib2_user_ws/src/user/
```

Put (or `git clone`) your team's ROS package there. Then build it **with the simulator's ROS** (you don't need ROS installed on your machine):

```bash
cd ~/int-ball2_simulator_docker
docker run --rm \
  -v "$(pwd)/ib2_user_ws:$(pwd)/ib2_user_ws" \
  ib2_simulator:latest \
  bash -c "source /opt/ros/melodic/setup.bash && \
           source /home/nvidia/IB2/Int-Ball2_platform_simulator/devel/setup.bash && \
           cd $(pwd)/ib2_user_ws && catkin_make"
```

✅ **Check:** the output ends without errors, and these folders now exist:
```bash
ls ~/int-ball2_simulator_docker/ib2_user_ws
# build  devel  src
```

---

## 9. Step 7: Build the user program image

The GSE starts your program inside an image called `ib2_user:0.1`, built from JAXA's `int-ball2_platform_works` template. Use the **melodic** branch; the repo's default branch is `noetic`, which is the wrong ROS version for Kibo-RPC:

```bash
cd ~
git clone -b melodic https://github.com/jaxa/int-ball2_platform_works.git platform_works
cd platform_works/platform_docker/template
docker build -t ib2_user:0.1 .
```

✅ **Check:**
```bash
docker images | grep ib2_user
# ib2_user   0.1   ...
```

---

## 10. Step 8: Start the simulator

### 10.1 Allow the containers to open windows

**Linux (VM or direct install):** run this in the terminal you'll use, once per login:
```bash
xhost +local:docker
```
**WSL2:** nothing to do; WSLg handles the windows.

### 10.2 Start the containers

```bash
cd ~/int-ball2_simulator_docker
PWD=$(pwd) docker compose up -d
```

✅ **Check:**
```bash
docker ps
# a container named ib2_simulator with status "Up"
```

### 10.3 Terminal 1: start the GSE (ground station GUI)

```bash
docker exec -it ib2_simulator bash
```
Then **inside the container**:
```bash
source /opt/ros/melodic/setup.bash
source /home/nvidia/IB2/Int-Ball2_platform_gse/devel/setup.bash
roslaunch platform_gui bringup.launch
```

### 10.4 Terminal 2: start the 3D simulator

Open a **second** terminal:
```bash
docker exec -it ib2_simulator bash
```
Then **inside the container**:
```bash
source /opt/ros/melodic/setup.bash
source /home/nvidia/IB2/Int-Ball2_platform_simulator/devel/setup.bash
rosrun platform_sim_tools simulator_bringup.sh
```

✅ **Check:** the GSE window and the Gazebo/RViz windows open, showing Int-Ball2 inside the Kibo module. Use the GSE to start and stop your user program.

### 10.5 Stop everything

Press `Ctrl + C` in both container terminals, then:
```bash
cd ~/int-ball2_simulator_docker
docker compose down
```

---

## 11. Everyday workflow

```bash
# 1. Edit your code in ~/int-ball2_simulator_docker/ib2_user_ws/src/user/

# 2. Rebuild it
cd ~/int-ball2_simulator_docker
docker run --rm \
  -v "$(pwd)/ib2_user_ws:$(pwd)/ib2_user_ws" \
  ib2_simulator:latest \
  bash -c "source /opt/ros/melodic/setup.bash && \
           source /home/nvidia/IB2/Int-Ball2_platform_simulator/devel/setup.bash && \
           cd $(pwd)/ib2_user_ws && catkin_make"

# 3. Restart the simulator (if it is running)
PWD=$(pwd) docker compose restart

# 4. Start the GSE and the simulator again (Step 8, terminals 1 and 2)
```

**Tips**
- After every `catkin_make`, `source devel/setup.bash` in any shell where you run your nodes.
- Read the Int-Ball2 API and coordinate frames in the **Int-Ball2 Technology Demonstration Platform User's Manual** before writing control logic (see the links below).
- Keep this repo's code in `ib2_user_ws/src/user/` (for example, clone this repo there, or symlink it) so building and committing use the same files.

---

## 12. Version rules for your code

The real Int-Ball2 on the ISS runs **Ubuntu 18.04**, so code that will fly must stick to these versions:

| Tool | Version |
|---|---|
| C++ compiler | **g++ 7.5.0** (Ubuntu/Linaro 7.5.0-3ubuntu1~18.04): C++14, partial C++17 |
| Python | **2.7.17** (Python 2) |
| ROS | **ROS Melodic** |
| Gazebo (simulator) | Gazebo 9 |

Avoid language features and libraries newer than these. Code that only works on a modern system can break on the real robot.

---

## 13. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `permission denied ... /var/run/docker.sock` | You're not in the `docker` group yet | Run `sudo usermod -aG docker $USER`, then log out and back in |
| `Cannot connect to the Docker daemon` | Docker isn't running | `sudo systemctl start docker` (on WSL: `sudo service docker start`) |
| `Error: No such container: ib2_simulator` | The containers aren't started | `cd ~/int-ball2_simulator_docker && PWD=$(pwd) docker compose up -d` |
| `Qt: cannot connect to X server` / no windows appear | X11 access not allowed, or `DISPLAY` mismatch | Linux: run `xhost +local:docker`. Compare `echo $DISPLAY` on your machine and `docker exec ib2_simulator bash -c 'echo $DISPLAY'` |
| Windows still don't appear | The X11 socket isn't mounted | Make sure `docker-compose.yml` still contains `/tmp/.X11-unix:/tmp/.X11-unix` |
| ROS command not found / setup errors | Environment not loaded | `source /opt/ros/melodic/setup.bash` (and the matching `devel/setup.bash`) in every new shell |
| Build fails at the Qt step | Wrong Qt email or password, or no internet | Check your login at <https://login.qt.io/login> and rebuild |
| `docker build` stops halfway (network) | Connection dropped | Run the same command again; Docker reuses the steps that already finished |
| Gazebo is very slow or black in a VM | No 3D acceleration | Turn on 3D acceleration (virt-manager: Virtio + OpenGL; VirtualBox: VMSVGA + 3D), and give the VM more CPU and RAM |
| `ib2_user image not found` warning | Step 7 skipped | Build `ib2_user:0.1` (Step 7) |
| Disk full during the build | Docker images are large | Free space, or clean up with `docker system prune` (removes unused images and containers) |
| Running on an M1/M2/M3 Mac | ARM is not supported | Use an x86 PC, or a teammate's machine |

**Logs**
```bash
docker logs ib2_simulator
```

**Using an NVIDIA GPU (optional, for faster Gazebo):** install the NVIDIA Container Toolkit, then in `docker-compose.yml` uncomment `gpus: all`, `NVIDIA_VISIBLE_DEVICES=all` and `NVIDIA_DRIVER_CAPABILITIES=all`.

---

## 14. Command cheat sheet

```bash
# Start the containers
cd ~/int-ball2_simulator_docker && PWD=$(pwd) docker compose up -d

# Open a shell in the simulator container
docker exec -it ib2_simulator bash

# Inside: start the GSE
source /opt/ros/melodic/setup.bash && source /home/nvidia/IB2/Int-Ball2_platform_gse/devel/setup.bash && roslaunch platform_gui bringup.launch

# Inside (second terminal): start the 3D simulator
source /opt/ros/melodic/setup.bash && source /home/nvidia/IB2/Int-Ball2_platform_simulator/devel/setup.bash && rosrun platform_sim_tools simulator_bringup.sh

# Stop everything
docker compose down

# Status, logs, disk use
docker ps
docker logs ib2_simulator
docker system df
```

---

## 15. Official links

- Kibo-RPC website: <https://jaxa.krpc.jp/>
- Int-Ball2 simulator (Docker), melodic branch: <https://github.com/jaxa/int-ball2_simulator_docker/tree/melodic>
- Int-Ball2 simulator source and the **User's Manual** (PDF in `docs/manual/`): <https://github.com/jaxa/int-ball2_simulator/tree/melodic>
- User program template (`platform_works`), melodic branch: <https://github.com/jaxa/int-ball2_platform_works/tree/melodic>
- ROS Melodic tutorials: <https://wiki.ros.org/ROS/Tutorials>
- Docker Engine on Ubuntu: <https://docs.docker.com/engine/install/ubuntu/>
- WSL install guide: <https://learn.microsoft.com/windows/wsl/install>
