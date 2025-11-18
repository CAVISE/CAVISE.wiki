# ✔️ Installation

## Install Carla
1. Download **CARLA** for Windows from the official releases.
2. (Optional) Move the contents of `AdditionalMaps_0.9.X` into:
   `CARLA_0.9.X/WindowsNoEditor`
3. In the `WindowsNoEditor` directory, create and activate a Python virtual environment (ensure your Python version matches CARLA’s requirements):

```
powershell
python -m venv venv
# or
py -3.10 -m venv venv
.\venv\Scripts\activate
pip install carla==0.9.X numpy psutil py-cpuinfo pygame python-tr
```

4. Start CARLA from the main directory:

```
./CarlaUE4.exe
```

5. Verify the Python API:

```
python .\PythonAPI\util\config.py --map Town06
```

6. CARLA is now ready. When running OpenCDA scenarios from inside the opencda container (using python opencda.py), you must specify

```
--carla-host host.docker.internal
```

## WSL

Ensure WSL is installed (tested on WSL2, Ubuntu 24.04.1 LTS). Docker must be available in WSL.

Clone the project into your working directory, then run:

```
python3 -m venv venv
source ./venv/bin/activate
pip install -r requirements.txt
source paths.conf
./setup.py
```

---

# ✔️ Build and Run the Simulator

## Using `run.sh` (Recommended)

This is the easiest way to start all required services.

> You do **not** need to manually build or run the CARLA container.

Build everything:

```
./run.sh build
```

Start everything:

```
./run.sh up
```

Run only specific services:

```
./run.sh build <service-name>
./run.sh up <service-name>
./run.sh restart <service-name>
./run.sh down <service-name>
```

---

## Using Docker Compose

Build and run all components:

```
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf build
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf up -d
```

Run specific services:

```
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf up -d <service-name>
```

Other commands:

```
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf restart <service-name>
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf down <service-name>
```

---

# ✔️ Build and Run the Simulator

## CARLA

Start Carla:

```
./CarlaUE4.exe
```

Low-quality rendering:

```
./CarlaUE4.exe --quality-level=Low
```

Headless mode:

```
./CarlaUE4.exe -RenderOffScreen
```

Change map or weather:

```
python ./PythonAPI/util/config.py --map Town06
python ./PythonAPI/util/config.py --weather ClearNoon
```

---

## SUMO

Enter the SUMO container:

```
docker exec -it sumo bash
```

Start SUMO:

```
sumo-gui -c /path/to/scenario.sumocfg --remote-port <port> --num-clients <n>
```

Example:

```
sumo-gui -c assets/rsu_check/rsu_check.sumocfg --remote-port 3000 --num-clients 2
```

---

## OpenCDA

Enter the container:

```
docker exec -it opencda bash
```

Run a scenario:

```
python opencda.py -t rsu_check --carla-host host.docker.internal
```

Run SUMO during simulation:

```
python opencda.py -t rsu_check --cosim --carla-host host.docker.internal
```

Free camera:

```
python opencda.py -t rsu_check --cosim --free-spectator --carla-host host.docker.internal
```

Run cooperative perception models:

```
python opencda.py -t rsu_check --cosim --free-spectator \
--with-coperception --model-dir opencda/coperception_models/pointpillar-where2comm-v2xset-50 \
--fusion-method intermediate --carla-host host.docker.internal
```

Help:

```
python opencda.py -h
```

---

## Artery

Enter the Artery container:

```
docker exec -it artery bash
cd build/Release/
```

Run scenario:

```
cmake --build . --target run_realistic_town06_cosim
```

Start SUMO first, then run the OpenCDA scenario:

```
python opencda.py -t realistic_town06_cosim -c --with-capi --carla-host host.docker.internal
```