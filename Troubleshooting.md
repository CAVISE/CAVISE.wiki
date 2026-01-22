## 1. Carla Error: "Town06 is not found"

Ensure the city has changed in Carla, then retry the scenario.

---

## 2. OpenCDA Error: "No module named ‘opencood.utils.box_overlaps’"

```bash
cd OpenCOOD
python opencood/utils/setup.py build_ext --inplace
```

---

## 3. Display Errors in Artery

```bash
qt.qpa.xcb: could not connect to display :0
```

Run on host:

```bash
xhost +local:docker
```