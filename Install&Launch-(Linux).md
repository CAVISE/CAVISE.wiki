# ✔️ Installation

## Install Dependencies

Ensure you have Python 3.10 or higher installed:

```bash
python3 -m venv venv
source venv/bin/activate
pip3 install -r requirements.txt
```

## Install Required Repositories

```bash
./setup.py
```

To install specific repositories:

```bash
./setup.py opencda
```

# ✔️ Build and Run the Simulator

## Using `run.sh` (Recommended)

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

## Using Docker Compose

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

# ✔️ Running Individual Components

## CARLA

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

## SUMO

Enter the SUMO container:

```bash
docker exec -it sumo bash
```

Start SUMO:

```bash
sumo-gui -c /path/to/scenario.sumocfg --remote-port <port> --num-clients <n>
```

Example:

```bash
sumo-gui -c assets/rsu_check/rsu_check.sumocfg --remote-port 3000 --num-clients 2
```

---

## OpenCDA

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
python opencda.py -t rsu_check --cosim --free-spectator \
--with-coperception --model-dir opencda/coperception_models/pointpillar-where2comm-v2xset-50 \
--fusion-method intermediate
```

Help:

```bash
python opencda.py -h
```

---

## Artery

Enter the Artery container:

```bash
docker exec -it artery bash
cd build/Release/
```

Run scenario:

```bash
cmake --build . --target run_realistic_town06_cosim
```

Start SUMO first, then run the OpenCDA scenario:

```bash
python opencda.py -t realistic_town06_cosim -c --with-capi
```