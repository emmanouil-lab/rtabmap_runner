# rtabmap_runner

This package contains the RTAB-Map launch setup used by the workspace. It does not build or install any local Python/C++ nodes anymore; it only keeps launch files and the RViz configuration needed for the active workflows.

## Kept Launch Files

```text
launch/sim_rtabmap_mrs.launch
launch/rtabmap_record_d455.launch
```

All older test/debug launch files and helper scripts were removed to keep the package focused.

## Simulation Pipeline

Run:

```bash
roslaunch rtabmap_runner sim_rtabmap_mrs.launch
```

This launch is for the MRS simulation setup. It starts:

```text
RTAB-Map RGB-D + IMU SLAM
depth_image_proc point_cloud_xyz nodelet
Voxblox ESDF server
RViz
```

Important inputs:

```text
/uav1/front_rgbd/color/image_raw
/uav1/front_rgbd/aligned_depth_to_color/image_raw
/uav1/front_rgbd/aligned_depth_to_color/camera_info
/uav1/mavros/imu/data
```

Important outputs for the view planner:

```text
/rtabmap/odom
/rtabmap/odom_local_map
/points
/esdf_server/esdf_map_out
/tf
/tf_static
```

## RealSense D455 Recording

Run:

```bash
roslaunch rtabmap_runner rtabmap_record_d455.launch
```

This launch is for a physical Intel RealSense D455 setup. It starts the RealSense camera, filters the IMU, runs RTAB-Map, and records a rosbag with camera, IMU, TF, RTAB-Map, MAVROS, and Vicon topics.

Before using it on another machine, check the rosbag output path inside:

```text
launch/rtabmap_record_d455.launch
```

## Notes

- There is no `scripts/` directory in this package anymore.
- Ground-truth trajectory helpers, inlier recoloring, odom arrow markers, pointcloud debug tools, and YOLO box stats were removed from this package.
- If one of those debug tools is needed again, add it intentionally and wire it through a separate debug launch file.
- `rviz/d455_view.rviz` is still installed because the kept launch files use it.
