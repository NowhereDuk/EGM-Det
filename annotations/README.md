# DroneVehicle-Ref Annotations

The **DroneVehicle-Ref** refined paired RGB–IR oriented vehicle annotations have been moved to a dedicated dataset repository:

- **Dataset repository:** [https://github.com/NowhereDuk/DroneVehicle-Ref](https://github.com/NowhereDuk/DroneVehicle-Ref)

To prepare annotations for EGM-Det training and evaluation, clone the dataset repository and copy its `annotations/` directory into the root of `EGM-Det/`:

```bash
git clone https://github.com/NowhereDuk/DroneVehicle-Ref.git
cp -r DroneVehicle-Ref/annotations ./
```
