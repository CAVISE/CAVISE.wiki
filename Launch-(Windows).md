# Build and Run the Simulator

## Using Docker Compose

Run all components:

```bash
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf build # Build
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf up -d # Start
```

To run specific services:

```bash
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf up -d <service-name>
```

Other Docker Compose commands:

```bash
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf restart <service-name>
docker compose -f dc-configs/docker-compose.yml --env-file paths.conf down <service-name>
```

## Using `run.sh`

Alternatively, use the predefined script:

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

## Using `interface.py`

Install dependencies and run the interface:

```bash
pip install -r requirements.txt
python interface.py
```

Go to **Admin Panel → Simulator Control Panel**, then click **Build**.

# Running Individual Components

### Carla

Enter the Carla container:

```bash
docker exec -it carla bash
```

Start Carla:

```bash
./CarlaUE4.sh
```

Lower quality settings:

```bash
./CarlaUE4.sh --quality-level=Low
```

Run in headless mode:

```bash
./CarlaUE4.sh -RenderOffScreen
```

Change map or weather:

```bash
./PythonAPI/util/config.py --map Town06
./PythonAPI/util/config.py --weather ClearNoon
```

## SUMO

Enter the SUMO container:

```bash
docker exec -it sumo bash
```

Start SUMO:

```bash
sumo-gui -c /path/to/scenario.sumocfg --remote-port x --num-clients n
```

Example:

```bash
sumo-gui -c assets/rsu_check/rsu_check.sumocfg --remote-port 3000 --num-clients 2
```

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

Enable free camera movement:

```bash
python opencda.py -t rsu_check --cosim --free-spectator
```

Run cooperative perception models:

```bash
python opencda.py -t rsu_check --cosim --free-spectator \
--with-coperception --model-dir opencda/coperception_models/pointpillar-where2comm-v2xset-50 --fusion-method intermediate
```

For help:

```bash
python opencda.py -h
```

## Artery

Enter the Artery container:

```bash
docker exec -it artery bash
cd build/Release/
```

Run a scenario in Artery:

```bash
cmake --build . --target run_realistic_town06_cosim
```

Start SUMO (see SUMO section), then run the OpenCDA scenario:

```bash
python opencda.py -t realistic_town06_cosim -c --with-capi
```