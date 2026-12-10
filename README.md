# ROS2 and Experimental Robotics, for students

The lab image, built from [this repository](https://github.com/sylvarg/docker-ros2-desktop-vnc) 
provides ROS 2 Jazzy, TurtleBot3 and Niryo Ned2 tools, and a
graphical desktop on Ubuntu 24.04 LTS. Docker runs the Linux container on your
Windows, macOS, or Linux host. You open the desktop in a browser with noVNC
and run the Webots simulator directly on the host.

## 1. Install Docker and download the image

Install Git and start Docker Desktop with the default settings. On Windows,
use Linux containers and run the host commands in PowerShell. On Linux, you can
also use Docker Engine with the Compose plugin.
[Download Docker Desktop](https://www.docker.com/products/docker-desktop/)

The image takes up about 10 GB. Leave extra disk space for the download and
your lab builds. Pull the lab image in a host terminal.

```sh
docker pull sylvarg/ros2-desktop-vnc:jazzy-webots-tb3-ned2
```

In Docker Desktop, you can also search for `sylvarg/ros2-desktop-vnc` in
**Images**, select the `jazzy-webots-tb3-ned2` tag, and click **Pull**.

## 2. Configure the container

Create a folder named `ROS2` on your desktop and open a host terminal there.
Create the `src` folder for your lab packages and clone this repository next
to it.

```sh
mkdir src
git clone https://github.com/sylvarg/ros2-experimental-robotics.git
cd ros2-experimental-robotics
```

The repository includes [compose.yaml](compose.yaml), which defines the
container, and environment profiles for Windows, macOS, and Linux. Open
the profile for your host system in a text editor.

| Host system | Profile |
| --- | --- |
| Windows (PowerShell) | `env.windows` |
| macOS | `env.macos` |
| Linux | `env.linux` |

| Setting | Value |
| --- | --- |
| `TZ` | Time zone inside the container. Keep `Europe/Paris` unless you need a different time zone. |
| `NTP_SERVERS` | On the lab Wi-Fi, enter the address provided by the instructor. Leave it empty to use Cloudflare and Ubuntu. Separate multiple servers with spaces in priority order. |
| `ROS2_WS_SRC_HOST_DIR` | Set this to `../src` for the layout above. You can also use an absolute path, such as `C:/Users/your-user/Desktop/ROS2/src` on Windows. The folder must already exist. |
| `WEBOTS_SHARED_HOST_DIR` | Absolute path to a directory where ROS 2 and Webots exchange simulation files. On Windows, replace `your-user` with the name of your user folder and keep the forward slashes. The Webots launcher creates this directory. |
| `WEBOTS_HOME` | Leave this empty to use the launcher's default installation path. Set it to the full installation path if Webots is installed elsewhere. |
| `SSH_KEY_PATH` | For a real TurtleBot3, set this to the absolute path of the private key supplied for the lab. Leave it empty for simulation. |

Docker mounts your host `src` folder at `~/ros2_ws/src` inside the container.
Edits you make there in the container also appear on your host.

The `time-sync` service runs alongside the desktop. It may adjust the system
clock after the desktop opens.

Docker mounts the supplied SSH key read-only. At startup, the image installs
it as `~/.ssh/id_rsa_tb3` if that file does not already exist. Keep the private
key outside this repository.

## 3. Start the local Webots server

Install Webots R2025a or later on your host. On macOS and Linux, make sure
`python3` is available in your terminal. On Windows, the launcher can offer to
install Python if needed. [Download Webots](https://github.com/cyberbotics/webots/releases/latest)

From the repository folder on your host, start the Python server with the
profile you just edited. Use that same file for Docker Compose.

**macOS and Linux**

```sh
sh local_webots_server/run_webots_host.sh --env-file env.macos
```

On Linux, replace `env.macos` with `env.linux`.

**Windows (PowerShell)**

```powershell
.\local_webots_server\run_webots_host.cmd --env-file env.windows
```

When the server prints `Waiting for connection on port 2000...`, leave that
terminal open. The container reaches the server through
`host.docker.internal`. When a lab launch requests a simulation, the server
opens Webots on your host and loads the world from the shared directory.
[Docker Desktop networking](https://docs.docker.com/desktop/features/networking/networking-how-tos/#connect-a-container-to-a-service-on-the-host)

To try Turtlesim before installing Webots, create the directory specified
by `WEBOTS_SHARED_HOST_DIR` yourself and continue to the next step.

## 4. Start the ROS 2 desktop

Open a second host terminal in the repository folder. You can also use the
**>_** terminal button in Docker Desktop. Start the container in the
background. The example uses `env.windows`. Use `env.macos` on macOS
or `env.linux` on Linux.

```sh
docker compose --env-file env.windows up -d
```

Check that the container is running in Docker Desktop's **Containers** view.
Open the ROS 2 desktop in your host browser and click **Connect**. You can use
the noVNC full-screen control for more room. [Open the ROS 2 desktop](http://localhost:6080)

If port 6080 is already in use, add `ROS2_VNC_PORT=6081` to your profile and
open the desktop on port 6081. If your instructor supplies an image under
a different tag, set `ROS2_IMAGE` in your profile.

## 5. Check ROS 2 with Turtlesim

On the Linux desktop, open **Terminator** to run commands in the container.
Right-click in the terminal and choose **Split horizontally**.

In the upper pane, start the simulator. A blue window with a turtle should
appear.

```sh
ros2 run turtlesim turtlesim_node
```

In the lower pane, start keyboard control. Keep that pane focused and use
the arrow keys to move the turtle.

```sh
ros2 run turtlesim turtle_teleop_key
```

Press Ctrl+C in each pane when you finish the test.

## Work on the lab packages

Use **VSCodium** on the Linux desktop to edit your code under
`~/ros2_ws/src`. Once you have the lab packages in that directory, build them
in a container terminal.

```sh
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

Run the launch command from the lab instructions in the same terminal. For
simulation labs, keep the host Webots server running.

## Stop, restart, and update

Use your platform's profile with every Compose command.

- Stop the desktop with `docker compose --env-file env.windows stop` or the
  **Stop** button in Docker Desktop. Stop the Webots server with Ctrl+C in
  its host terminal.
- For the next lab, start Docker and use the **Start** button in Docker
  Desktop or run `docker compose --env-file env.windows start`. Start the
  host Webots server again for simulation.
- To recreate the container from scratch, run
  `docker compose --env-file env.windows down`, then
  `docker compose --env-file env.windows up -d`. The mounted host folders keep
  their files. Changes elsewhere in the container, including build outputs,
  are discarded when the container is removed.

To update the setup, run the following from the repository folder on the host.

```sh
git pull
docker compose --env-file env.windows pull
docker compose --env-file env.windows up -d
```

Restart the Webots server to load any launcher updates.

## Repository maintenance

Make shared changes to the `env.*` templates and Webots launchers on the
`main` branch of the Docker image repository. This repository's sync
workflow checks upstream every hour and records the source commit when it
copies changes. You can also run the workflow manually from the **Actions**
tab. GitHub suspends scheduled runs in public repositories after 60 days
without activity. [GitHub Actions schedule documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)

Publish `sylvarg/ros2-desktop-vnc:jazzy-webots-tb3-ned2` for `linux/amd64`
and `linux/arm64` to support both PCs and Apple Silicon Macs. Build from a
clean clone and rebuild the parent images without the lab SSH private key.
The Ned2 build can reuse a local TB3 image and inherit its key.
[Ned2 image sources](https://github.com/sylvarg/docker-ros2-desktop-vnc/tree/main/jazzy-webots-tb3-ned2)
