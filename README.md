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

In the `sim` container, start Nav2:

```bash
source /workspace/install/setup.bash
ros2 launch robot_navigation2_ackm bringup_launch.py
```

By default, bringup loads the Bookstore map from
`aws_robomaker_bookstore_world/maps/turtlebot3_waffle_pi/map.yaml`, uses Gazebo's
simulation clock, and reads this package's `config/nav2_params.yaml`.
Use `map:=/path/to/map.yaml` to select another map.

## MPPI controller settings

The `FollowPath` controller is configured in [config/nav2_params.yaml](config/nav2_params.yaml).

| Setting | Value |
| --- | --- |
| Local controller | `nav2_mppi_controller::MPPIController` |
| Motion model and minimum turning radius | Ackermann, 0.61 m |
| Control frequency and model time step | 20 Hz and 0.05 s |
| Prediction horizon and batch size | 32 steps (1.6 s), 1,000 candidate trajectories per iteration |
| Longitudinal speed range | 0 to 1.39 m/s (up to about 5 km/h) |
| Maximum yaw rate | 1.0 rad/s |
| Longitudinal acceleration and deceleration limits | +1.5 and −1.0 m/s² |
| Local costmap | 5 × 5 m |
| Goal position and yaw tolerances | 0.25 m and 0.25 rad |

- The 0.61 m turning radius uses the larger of the two low-speed turning radii estimated from TT02 wheel odometry. The local costmap covers about 2.22 m of forward travel over the prediction horizon at maximum speed.
- `VelocityDeadbandCritic` penalizes longitudinal speeds below 0.10 m/s to account for the separate Gazebo drive deadband. The Velocity Smoother applies the command limits, and Collision Monitor checks the resulting commands before forwarding them to Gazebo.

## Smac Hybrid-A* planner settings

| Setting | Value |
| --- | --- |
| Global planner ID and plugin | `GridBased` / `nav2_smac_planner::SmacPlannerHybrid` |
| Search motion model | `DUBIN` (forward only) |
| Minimum turning radius | 0.61 m, matching MPPI |
| Heading quantization | 72 bins (5° per bin) |
| Planner goal tolerance | 0.15 m |
| Allow traversal of unknown cells | `true` |
| Expected planner frequency | 20 Hz |

- Waypoint positions and headings need enough clearance for a forward turn.
- The current global inflation radius is 0.30 m. During a separate run, Nav2 warned that this was smaller than the computed circumscribed radius (about 0.314 m). That run aborted on a replan with `Start occupied`. The reason the current pose was classified as occupied remains unconfirmed.

## Gazebo verification

- Nav2 accepted a straight `NavigateToPose` goal at `(1.0, 0.0)` in the Bookstore map and returned `SUCCEEDED` with error code `0`.
- At the end of the run, wheel odometry reported about 0.81 m of forward travel and 0.00 m/s. The configured goal position tolerance was 0.25 m.
- With Smac and MPPI, a Bookstore `NavigateThroughPoses` test with three waypoints and gentle turns returned `SUCCEEDED` with error code `0`. Wheel odometry recorded about 3.67 m of travel, and no recovery was reported.
- Tight turns, obstacle avoidance, and goal tracking at 5 km/h remain unverified for the Smac and MPPI combination.
