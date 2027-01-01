# robot_navigation2_ackm

This package includes Nav2 launch files and configuration for the TT02 Ackermann robot in the AWS RoboMaker Bookstore simulation.

## Folder

```text
.
├── config
│   └── nav2_params.yaml       # AMCL, planners, controllers, and costmaps
├── launch
│   ├── bringup_launch.py     # Main entry point for localization and navigation
│   ├── localization_launch.py # Map server and AMCL
│   ├── navigation_launch.py  # Nav2 planning and control
│   ├── rviz_launch.py        # Optional standalone RViz launch
│   └── slam_launch.py        # SLAM Toolbox launch
├── resource
│   └── robot_navigation2_ackm
├── robot_navigation          # Python package
├── test
├── package.xml
├── setup.cfg
├── setup.py
└── README.md
```

## Run

In the `sim` container, start the TT02 simulation:

```bash
source /workspace/install/setup.bash
ros2 launch robot_description2_ackm test_ign.launch.py
```

In a second terminal in the same container, start Nav2:

```bash
source /workspace/install/setup.bash
ros2 launch robot_navigation2_ackm bringup_launch.py
```

By default, bringup loads the Bookstore map from
`aws_robomaker_bookstore_world/maps/turtlebot3_waffle_pi/map.yaml`, uses Gazebo's
simulation clock, and reads this package's `config/nav2_params.yaml`.
Use `map:=/path/to/map.yaml` to select another map.
