# 1. Installation

## 1.1 Install Carla (Windows)
1. Download **CARLA** for Windows from the official releases.
2. (Optional) Move the contents of `AdditionalMaps_0.9.X` into:
   `CARLA_0.9.X/WindowsNoEditor`
3. In the `WindowsNoEditor` directory, create and activate a Python virtual environment (ensure your Python version matches CARLA’s requirements):

```powershell
python -m venv venv
# or
py -3.10 -m venv venv
.\venv\Scripts\activate
pip install carla==0.9.X numpy psutil py-cpuinfo pygame python-tr
```

4. Start CARLA from the main directory:

```powershell
./CarlaUE4.exe
```

5. Verify the Python API:

```powershell
python .\PythonAPI\util\config.py --map Town06
```

6. CARLA is now ready. When running OpenCDA scenarios from inside the opencda container (using python opencda.py), you must specify

```
--carla-host host.docker.internal
```

## 1.2 Install Dependencies

### 1.2.1 WSL (Windows)
> Ensure WSL is installed (tested on WSL2, Ubuntu 24.04.1 LTS). Docker must be available in WSL.

> Ensure you have Python 3.10 or higher installed

Clone the project into your working directory, then run:

```bash
python3 -m venv venv
source ./venv/bin/activate
pip install -r requirements.txt
```

### 1.2.2 Linux
> Ensure you have Python 3.10 or higher installed
```bash
python3 -m venv venv
source ./venv/bin/activate
pip3 install -r requirements.txt
```

## 1.3 Install Required Repositories

Before running the setup script, ensure the base paths are configured:

```bash
source paths.conf
```

### Install All Repositories (Interactive Version Selection)

```bash
./setup.py
```

---

### Install a Specific Repository

Clone only `opencda`:

```bash
./setup.py opencda
```

Clone only `artery`:

```bash
./setup.py artery
```

---

### Install with Explicit Version (Branch or Tag)

You can skip the interactive prompt by specifying a version directly.

#### opencda

```bash
./setup.py -o main
```

or

```bash
./setup.py --opencda-version v0.1.0
```

#### artery

```bash
./setup.py -a develop
```

or

```bash
./setup.py --artery-version v0.1.0
```

---

### Install Specific Repository with Specific Version

```bash
./setup.py opencda -o v0.1.0
```

```bash
./setup.py artery -a develop
```

---

### Install Both with Explicit Versions

```bash
./setup.py -o main -a develop
```

---

# 2. Build and Run the Simulator

## 2.1 Using `run.sh` (Recommended)

> You do **not** need to manually build or run the CARLA container on Windows.

Build everything:

```bash
./run.sh build
```

Start everything:

```bash
./run.sh up
```

Run specific services:

```bash
./run.sh build <service-name>
./run.sh up <service-name>
./run.sh restart <service-name>
./run.sh down <service-name>
```

---

## 2.2 Using Docker Compose

Build and start all components:

```bash
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf build
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf up -d
```

Run specific services:

```bash
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf up -d <service-name>
```

Other commands:

```bash
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf restart <service-name>
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf down <service-name>
```

---

# 3. Running Individual Components

## 3.1 CARLA (Windows)

Start CARLA:

```bash
./CarlaUE4.exe
```

Low-quality rendering:

```bash
./CarlaUE4.exe --quality-level=Low
```

Headless mode:

```bash
./CarlaUE4.exe -RenderOffScreen
```

Change map or weather:

```bash
python .\PythonAPI\util\config.py --map Town06
python .\PythonAPI\util\config.py --weather ClearNoon
```

---

## 3.2 CARLA (Linux)

Enter the CARLA container:

```bash
docker exec -it carla bash
```

Start CARLA:

```bash
./CarlaUE4.sh
```

Low-quality rendering:

```bash
./CarlaUE4.sh --quality-level=Low
```

Headless mode:

```bash
./CarlaUE4.sh -RenderOffScreen
```

Change map or weather:

```bash
./PythonAPI/util/config.py --map Town06
./PythonAPI/util/config.py --weather ClearNoon
```

---

## 3.3 SUMO

Enter the SUMO container:

```bash
docker exec -it sumo bash
```

Start SUMO:

```bash
sumo-gui -c /path/to/scenario.sumocfg --remote-port <port> --num-clients <n>
```

Start SUMO in non-GUI mode:

```bash
sumo -c /path/to/scenario.sumocfg --remote-port <port> --num-clients <n>
```

Example:

```bash
sumo-gui -c assets/rsu_check/rsu_check.sumocfg --remote-port 3000 --num-clients 2
```

---

## 3.4 OpenCDA

> On Windows, you need to specify the `--carla-host host.docker.internal` parameter

Enter the OpenCDA container:

```bash
docker exec -it opencda bash
```

Run a scenario:

```bash
python opencda.py -t rsu_check
```

Run SUMO during simulation:

```bash
python opencda.py -t rsu_check --cosim
```

Free camera:

```bash
python opencda.py -t rsu_check --cosim --free-spectator
```

Run cooperative perception models:

```bash
python opencda.py -t rsu_check --cosim --with-coperception \
--model-dir opencda/coperception_models/pointpillar-where2comm-intermediate-v2xsim-50 --fusion-method intermediate
```

Help:

```bash
python opencda.py -h
```

---

## 3.5 Artery

Enter the Artery container:

```bash
docker exec -it artery bash
```

Then, ensure cached build directory exists:

```bash
ls /cached-build/Debug
```

Upon container start, working directory with source code gets mounted to */workspaces/artery* (mimics devcontainer layout).
You may run builds and start Artery from there. To run build, use the following template:

```bash
cd /workspaces/artery
./tools/build.py -cb --build-dir /cached-build <any other build args>
```

Make sure to re-run this after changing any part in Artery source code. To run the simulation, use (Qt frontend):

```bash
./tools/run_artery.py -l /cached-build/Debug/run-artery.ini -s scenarios/<scenario>
```

Or, more lightweight version (Pure command line frontend):

```bash
./tools/run_artery.py -l /cached-build/Debug/run-artery.ini -s scenarios/<scenario> -u Cmdenv
```

With any configuration different to general:

```bash
./tools/run_artery.py -l /cached-build/Debug/run-artery.ini -s scenarios/<scenario>k -u Cmdenv -c <configuration>
```

For example, you can run the base CAPI scenario:

```bash
./tools/run_artery.py -l /cached-build/Debug/run-artery.ini -s scenarios/capi -u Cmdenv
```
> The capi scenario is a base setup and can be used with any OpenCDA scenario.

You may also use CMake (Beware, killing OMNeT++ instance in this case is much harder):

```bash
cmake --build /cached-build/Debug --target run_<scenario>
```

Start SUMO first, then run the OpenCDA scenario:

```bash
python opencda.py -t <scenario> -c --with-capi
```