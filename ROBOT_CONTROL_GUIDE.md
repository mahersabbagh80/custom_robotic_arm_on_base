ö# 🎮 Robot Control Guide - Mobile Base + Robotic Arm

## 🚀 Quick Start

### 1. Launch the Simulation (if not already running)

```zsh
cd /home/maher/ROS2_mini_projects/custom_robotic_arm_on_base
source install/setup.zsh
ros2 launch my_robot_bringup my_robot_gazebo.launch.xml
```

---

## 🚗 CONTROLLING THE MOBILE BASE

The mobile base uses a **differential drive controller** listening on `/cmd_vel`

### Using Keyboard Teleop (Recommended)

```zsh
# In a new terminal (keep Gazebo running)
source install/setup.zsh
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

**Keyboard Controls:**

- `i` = Move forward
- `,` = Move backward
- `j` = Turn left
- `l` = Turn right
- `k` = Stop
- `q/z` = Increase/decrease linear speed
- `w/x` = Increase/decrease angular speed
- `SPACE` = Emergency stop

### Manual Command (No Keyboard)

```zsh
# Move forward at 0.5 m/s
ros2 topic pub --rate 10 /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.5, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"

# Turn in place (rotate)
ros2 topic pub --rate 10 /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.5}}"

# Stop the robot
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
```

---

## 🦾 CONTROLLING THE ROBOTIC ARM

The arm uses the **joint_pose_trajectory** plugin listening on `/set_joint_trajectory`

### Move Arm to Home Position (both joints at 0°)

```zsh
ros2 topic pub -1 /set_joint_trajectory trajectory_msgs/msg/JointTrajectory \
  '{header: {frame_id: arm_base_link},
    joint_names: [arm_base_forearm_joint, forearm_hand_joint],
    points: [{positions: [0.0, 0.0], time_from_start: {sec: 2}}]}'
```

### Move to 45° (0.785 radians)

```zsh
ros2 topic pub -1 /set_joint_trajectory trajectory_msgs/msg/JointTrajectory \
  '{header: {frame_id: arm_base_link},
    joint_names: [arm_base_forearm_joint, forearm_hand_joint],
    points: [{positions: [0.785, 0.785], time_from_start: {sec: 3}}]}'
```

### Move to Maximum Extension (90° = 1.57 radians)

```zsh
ros2 topic pub -1 /set_joint_trajectory trajectory_msgs/msg/JointTrajectory \
  '{header: {frame_id: arm_base_link},
    joint_names: [arm_base_forearm_joint, forearm_hand_joint],
    points: [{positions: [1.57, 1.57], time_from_start: {sec: 3}}]}'
```

### Custom Position (independent joint control)

```zsh
# First joint at 30°, second joint at 60°
ros2 topic pub -1 /set_joint_trajectory trajectory_msgs/msg/JointTrajectory \
  '{header: {frame_id: arm_base_link},
    joint_names: [arm_base_forearm_joint, forearm_hand_joint],
    points: [{positions: [0.524, 1.047], time_from_start: {sec: 2}}]}'
```

### Multi-Point Trajectory (sequence of movements)

```zsh
ros2 topic pub -1 /set_joint_trajectory trajectory_msgs/msg/JointTrajectory \
  '{header: {frame_id: arm_base_link},
    joint_names: [arm_base_forearm_joint, forearm_hand_joint],
    points: [
      {positions: [0.0, 0.0], time_from_start: {sec: 0}},
      {positions: [0.785, 0.785], time_from_start: {sec: 2}},
      {positions: [1.57, 1.57], time_from_start: {sec: 4}},
      {positions: [0.0, 0.0], time_from_start: {sec: 6}}
    ]}'
```

---

## 🎯 COMBINED CONTROL (Drive + Arm)

### Example: Drive forward while raising arm

```zsh
# Terminal 1: Start driving forward
ros2 topic pub --rate 10 /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.3, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"

# Terminal 2: Move arm to extended position
ros2 topic pub -1 /set_joint_trajectory trajectory_msgs/msg/JointTrajectory \
  '{header: {frame_id: arm_base_link},
    joint_names: [arm_base_forearm_joint, forearm_hand_joint],
    points: [{positions: [1.57, 1.57], time_from_start: {sec: 3}}]}'

# Terminal 1: Stop driving (Ctrl+C or send stop command)
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
```

---

## 📊 MONITORING & DEBUGGING

### Check Available Topics

```zsh
ros2 topic list
```

Expected topics:

- `/cmd_vel` - Mobile base velocity commands
- `/set_joint_trajectory` - Arm trajectory commands
- `/joint_states` - Current joint positions
- `/odom` - Odometry (robot position)
- `/camera_sensor/image_raw` - Camera feed
- `/camera_sensor/camera_info` - Camera info

### Monitor Joint States (see current arm position)

```zsh
ros2 topic echo /joint_states
```

### Monitor Robot Odometry (see where robot is)

```zsh
ros2 topic echo /odom
```

### View Camera Feed

```zsh
ros2 run rqt_image_view rqt_image_view
# Select /camera_sensor/image_raw from dropdown
```

### Check TF Transforms

```zsh
ros2 run rqt_tf_tree rqt_tf_tree
```

---

## 🧮 ANGLE CONVERSION REFERENCE

| Degrees | Radians | Use Case        |
| ------- | ------- | --------------- |
| 0°      | 0.0     | Home position   |
| 15°     | 0.262   | Slight raise    |
| 30°     | 0.524   | Low position    |
| 45°     | 0.785   | Mid position    |
| 60°     | 1.047   | High position   |
| 75°     | 1.309   | Very high       |
| 90°     | 1.571   | Maximum (limit) |

**Formula**: radians = degrees × (π / 180) = degrees × 0.01745

---

## 🎬 QUICK TEST SEQUENCE

### Full Robot Test (copy-paste these one by one):

```zsh
# 1. Move arm to home
ros2 topic pub -1 /set_joint_trajectory trajectory_msgs/msg/JointTrajectory \
  '{header: {frame_id: arm_base_link}, joint_names: [arm_base_forearm_joint, forearm_hand_joint], points: [{positions: [0.0, 0.0], time_from_start: {sec: 1}}]}'

# Wait 2 seconds

# 2. Raise arm to 45°
ros2 topic pub -1 /set_joint_trajectory trajectory_msgs/msg/JointTrajectory \
  '{header: {frame_id: arm_base_link}, joint_names: [arm_base_forearm_joint, forearm_hand_joint], points: [{positions: [0.785, 0.785], time_from_start: {sec: 2}}]}'

# Wait 3 seconds

# 3. Extend arm to 90°
ros2 topic pub -1 /set_joint_trajectory trajectory_msgs/msg/JointTrajectory \
  '{header: {frame_id: arm_base_link}, joint_names: [arm_base_forearm_joint, forearm_hand_joint], points: [{positions: [1.57, 1.57], time_from_start: {sec: 2}}]}'

# Wait 3 seconds

# 4. Return to home
ros2 topic pub -1 /set_joint_trajectory trajectory_msgs/msg/JointTrajectory \
  '{header: {frame_id: arm_base_link}, joint_names: [arm_base_forearm_joint, forearm_hand_joint], points: [{positions: [0.0, 0.0], time_from_start: {sec: 3}}]}'
```

---

## 🐛 TROUBLESHOOTING

### Arm not moving?

1. Check if trajectory topic exists: `ros2 topic list | grep trajectory`
2. Check if joints are published: `ros2 topic echo /joint_states`
3. Verify time_from_start is > 0 seconds
4. Check Gazebo console for errors

### Robot not driving?

1. Check if cmd_vel exists: `ros2 topic list | grep cmd_vel`
2. Try teleop_twist_keyboard for easier control
3. Check if wheels are touching ground in Gazebo

### Commands too long to type?

Create bash aliases in `~/.zshrc`:

```zsh
alias arm_home='ros2 topic pub -1 /set_joint_trajectory trajectory_msgs/msg/JointTrajectory '"'"'{header: {frame_id: arm_base_link}, joint_names: [arm_base_forearm_joint, forearm_hand_joint], points: [{positions: [0.0, 0.0], time_from_start: {sec: 2}}]}'"'"''

alias arm_up='ros2 topic pub -1 /set_joint_trajectory trajectory_msgs/msg/JointTrajectory '"'"'{header: {frame_id: arm_base_link}, joint_names: [arm_base_forearm_joint, forearm_hand_joint], points: [{positions: [1.57, 1.57], time_from_start: {sec: 3}}]}'"'"''
```

Then just type: `arm_home` or `arm_up`

---

## 📝 NOTES

- **Mobile base**: Continuous control via `/cmd_vel` (keep publishing or use teleop)
- **Arm**: Single-shot commands via `/set_joint_trajectory` (one command = one movement)
- **Coordinate system**: X forward, Y left, Z up
- **Joint limits**: 0 to 1.57 radians (0° to 90°)
- **Velocity limits**: 2.0 rad/s (realistic speed after fixes)

---

**Happy controlling! 🎮🤖**
