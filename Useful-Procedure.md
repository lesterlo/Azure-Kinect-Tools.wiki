# Record Procedure

## Method 1: Using ROS to record

```bash
# Avalible topic: [/rgb/image_raw, /points2,  /body_tracking_data]
rosbag record -o "File Prefix name" --duration=30 /points2 /body_tracking_data /tf /tf_static
```

# Playback Procedure