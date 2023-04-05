Welcome to the nesfr_vr_bringup wiki!


```
ros2 launch nesfr_vr_bringup nesfr_vr.launch.py 
```

```
ros2 launch nesfr4_vr_bringup nesfr4_vr.launch.py 
```
```
ros2 launch nesfr7_vr_bringup nesfr7_vr.launch.py 
```

## Run NESFR7
```
colcon build --symlink-install --packages-select nesfr_teleop nesfr_bridge
```
```
ros2 launch nesfr_bridge simple.launch.py
```