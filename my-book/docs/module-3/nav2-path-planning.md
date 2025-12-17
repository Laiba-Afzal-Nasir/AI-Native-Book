---
sidebar_position: 4
---

# Path Planning with Nav2

## Introduction to Nav2 for Bipedal Navigation

Navigation2 (Nav2) is the standard navigation framework for ROS 2, providing a complete solution for path planning, execution, and navigation. While traditionally used for wheeled robots, Nav2 can be configured for bipedal humanoid movement with appropriate parameters and custom plugins to account for the unique challenges of legged locomotion.

Nav2 for humanoid robots must address several key differences from wheeled navigation:
- **Footstep planning**: Planning paths based on discrete foot placements
- **Balance constraints**: Maintaining center of mass within support polygons
- **Terrain adaptability**: Navigating uneven surfaces suitable for bipedal locomotion
- **Dynamic stability**: Ensuring stable movement during transitions

## Configuring Nav2 for Bipedal Humanoid Movement

### Understanding Bipedal Navigation Challenges

Bipedal navigation presents unique challenges that require specialized Nav2 configuration:

- **Footstep constraints**: Paths must account for discrete foot placement positions
- **Balance requirements**: Robot must maintain stability throughout the navigation
- **Step size limitations**: Maximum distance between consecutive foot placements
- **Terrain requirements**: Surface must support bipedal locomotion (not too steep, adequate friction)

### Nav2 Architecture for Humanoid Robots

The Nav2 stack for humanoid robots includes specialized components:

- **Footstep Planner**: Custom planner for discrete footstep generation
- **Bipedal Controller**: Specialized controller for legged locomotion
- **Balance Manager**: System to maintain robot stability during navigation
- **Terrain Analyzer**: Component to evaluate terrain suitability for bipedal movement

### Humanoid-Specific Configuration Parameters

When configuring Nav2 for bipedal robots, several parameters need special attention:

**Costmap Configuration**:
- **Robot footprint**: Define as a bounding box that represents the robot's stable base when standing
- **Inflation radius**: Adjust for humanoid step size and safety margins
- **Resolution**: Set high enough to represent terrain features relevant to foot placement

**Controller Configuration**:
- **Velocity limits**: Set appropriate for bipedal walking speeds
- **Tolerance values**: Account for the discrete nature of footstep placement
- **Step size constraints**: Ensure generated paths respect the robot's maximum step distance

### Basic Nav2 Configuration for Humanoid Robots

Example Nav2 configuration for bipedal navigation:
```yaml
# Nav2 configuration for humanoid robot
amcl:
  ros__parameters:
    use_sim_time: True
    alpha1: 0.2
    alpha2: 0.2
    alpha3: 0.2
    alpha4: 0.2
    alpha5: 0.2
    base_frame_id: "base_footprint"
    beam_skip_distance: 0.5
    beam_skip_error_threshold: 0.9
    beam_skip_threshold: 0.3
    do_beamskip: false
    global_frame_id: "map"
    lambda_short: 0.1
    laser_likelihood_max_dist: 2.0
    laser_max_range: 100.0
    laser_min_range: -1.0
    laser_model_type: "likelihood_field"
    max_beams: 60
    max_particles: 2000
    min_particles: 500
    odom_frame_id: "odom"
    pf_err: 0.05
    pf_z: 0.99
    recovery_alpha_fast: 0.0
    recovery_alpha_slow: 0.0
    resample_interval: 1
    robot_model_type: "nav2_amcl::DifferentialMotionModel"
    save_pose_rate: 0.5
    sigma_hit: 0.2
    tf_broadcast: true
    transform_tolerance: 1.0
    update_min_a: 0.2
    update_min_d: 0.2
    z_hit: 0.5
    z_max: 0.05
    z_rand: 0.5
    z_short: 0.05

bt_navigator:
  ros__parameters:
    use_sim_time: True
    global_frame: "map"
    robot_base_frame: "base_link"
    odom_topic: "/odom"
    bt_loop_duration: 10
    default_server_timeout: 20
    enable_groot_monitoring: True
    groot_zmq_publisher_port: 1666
    groot_zmq_server_port: 1667
    # Specify the path where the behavior tree XML files are located
    plugin_lib_names:
    - nav2_compute_path_to_pose_action_bt_node
    - nav2_compute_path_through_poses_action_bt_node
    - nav2_follow_path_action_bt_node
    - nav2_back_up_action_bt_node
    - nav2_spin_action_bt_node
    - nav2_wait_action_bt_node
    - nav2_clear_costmap_service_bt_node
    - nav2_is_stuck_condition_bt_node
    - nav2_goal_reached_condition_bt_node
    - nav2_goal_updated_condition_bt_node
    - nav2_initial_pose_received_condition_bt_node
    - nav2_reinitialize_global_localization_service_bt_node
    - nav2_rate_controller_bt_node
    - nav2_distance_controller_bt_node
    - nav2_speed_controller_bt_node
    - nav2_truncate_path_action_bt_node
    - nav2_goal_updater_node_bt_node
    - nav2_recovery_node_bt_node
    - nav2_pipeline_sequence_bt_node
    - nav2_round_robin_node_bt_node
    - nav2_transform_available_condition_bt_node
    - nav2_time_expired_condition_bt_node
    - nav2_path_expiring_timer_condition
    - nav2_distance_traveled_condition_bt_node
    - nav2_single_trigger_bt_node
    - nav2_is_battery_low_condition_bt_node
    - nav2_navigate_through_poses_action_bt_node
    - nav2_navigate_to_pose_action_bt_node
    - nav2_remove_passed_goals_action_bt_node
    - nav2_planner_selector_bt_node
    - nav2_controller_selector_bt_node
    - nav2_goal_checker_selector_bt_node
    - nav2_controller_cancel_bt_node
    - nav2_path_longer_on_approach_bt_node
    - nav2_wait_cancel_bt_node

controller_server:
  ros__parameters:
    use_sim_time: True
    controller_frequency: 20.0
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.5
    min_theta_velocity_threshold: 0.001
    progress_checker_plugin: "progress_checker"
    goal_checker_plugin: "goal_checker"
    controller_plugins: ["FollowPath"]

    # Humanoid-specific controller configuration
    FollowPath:
      plugin: "nav2_mppi_controller::MPPIController"
      time_steps: 50
      model_dt: 0.05
      batch_size: 1000
      vx_std: 0.2
      vy_std: 0.05
      wz_std: 0.3
      vx_max: 0.4
      vx_min: -0.2
      vy_max: 0.1
      wz_max: 0.5
      sim_period: 0.05
      speed_scaling_factor: 0.1
      max_iteration: 3
      motion_model: "DiffDrive"
      aux_costmap_dims: [10, 10, 3.1415]
      reference_smoothing: False
      goal_dist_tolerance: 0.25  # Increased for humanoid stability
      goal_angle_tolerance: 0.25
      xy_goal_tolerance: 0.25
      trans_stopped_velocity: 0.05
      short_circuit_trajectory: True
      debug_cost_data: False
      publish_cost_grid_per_cycle: False
      # Humanoid-specific parameters
      step_size_limit: 0.3  # Maximum step size for bipedal movement
      balance_constraint: 0.15  # Balance maintenance threshold

local_costmap:
  local_costmap:
    ros__parameters:
      update_frequency: 5.0
      publish_frequency: 2.0
      global_frame: "odom"
      robot_base_frame: "base_link"
      use_sim_time: True
      rolling_window: true
      width: 6
      height: 6
      resolution: 0.05  # Higher resolution for detailed terrain analysis
      robot_radius: 0.3  # Humanoid robot radius
      plugins: ["voxel_layer", "inflation_layer"]
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 0.55
      voxel_layer:
        plugin: "nav2_costmap_2d::VoxelLayer"
        enabled: True
        publish_voxel_map: True
        origin_z: 0.0
        z_resolution: 0.2
        z_voxels: 8
        max_obstacle_height: 2.0
        mark_threshold: 0
        observation_sources: "scan"
        scan:
          topic: "/scan"
          max_obstacle_height: 2.0
          clearing: True
          marking: True
          data_type: "LaserScan"
          raytrace_max_range: 3.0
          raytrace_min_range: 0.0
          obstacle_max_range: 2.5
          obstacle_min_range: 0.0
      always_send_full_costmap: True

global_costmap:
  global_costmap:
    ros__parameters:
      update_frequency: 1.0
      publish_frequency: 0.5
      global_frame: "map"
      robot_base_frame: "base_link"
      use_sim_time: True
      robot_radius: 0.3
      resolution: 0.05
      plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        enabled: True
        observation_sources: "scan"
        scan:
          topic: "/scan"
          max_obstacle_height: 2.0
          clearing: True
          marking: True
          data_type: "LaserScan"
          raytrace_max_range: 3.0
          raytrace_min_range: 0.0
          obstacle_max_range: 2.5
          obstacle_min_range: 0.0
      static_layer:
        plugin: "nav2_costmap_2d::StaticLayer"
        map_subscribe_transient_local: True
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 0.55  # Adjusted for humanoid safety margin
      always_send_full_costmap: True

planner_server:
  ros__parameters:
    expected_planner_frequency: 20.0
    planner_plugins: ["GridBased"]
    GridBased:
      plugin: "nav2_navfn_planner::NavfnPlanner"
      tolerance: 0.5  # Increased for humanoid navigation
      use_astar: false
      allow_unknown: true
```

### Custom Footstep Planner Integration

For true bipedal navigation, you may need to implement or integrate a custom footstep planner:

- **Footstep planner plugin**: A custom Nav2 plugin that generates discrete footstep plans
- **Balance constraint checking**: Ensures each planned footstep maintains robot stability
- **Gait pattern integration**: Coordinates left and right foot placements according to walking patterns
- **Step size validation**: Verifies that planned steps are within the robot's physical capabilities

## Integration with ROS 2 Controllers for Stable Locomotion

### Humanoid-Specific Controller Architecture

For bipedal navigation, ROS 2 controllers must work closely with Nav2 to ensure stable locomotion:

- **Footstep Controller**: Manages discrete foot placement
- **Balance Controller**: Maintains robot stability during movement
- **Trajectory Generator**: Creates smooth paths for leg movement
- **Gait Controller**: Manages walking patterns and rhythms

### ROS 2 Control Framework Integration

Example integration with ROS 2 controllers:
```python
# Humanoid navigation controller integration
import rclpy
from rclpy.node import Node
from nav_msgs.msg import Path
from geometry_msgs.msg import PoseStamped
from sensor_msgs.msg import JointState
from std_msgs.msg import Float64MultiArray
from builtin_interfaces.msg import Duration
from rclpy.duration import Duration as RclDuration
from control_msgs.action import FollowJointTrajectory
from trajectory_msgs.msg import JointTrajectory, JointTrajectoryPoint

class HumanoidNavigationController(Node):
    def __init__(self):
        super().__init__('humanoid_navigation_controller')

        # Navigation path subscriber
        self.path_sub = self.create_subscription(
            Path, '/plan', self.path_callback, 10)

        # Joint trajectory publisher for humanoid legs
        self.joint_trajectory_pub = self.create_publisher(
            JointTrajectory, '/joint_trajectory', 10)

        # Balance feedback subscriber
        self.balance_sub = self.create_subscription(
            Float64MultiArray, '/balance_feedback', self.balance_callback, 10)

        # Initialize humanoid-specific parameters
        self.step_size_limit = 0.3  # Maximum step size
        self.balance_threshold = 0.15  # Balance maintenance threshold
        self.current_balance = 0.0

        # Timer for control loop
        self.control_timer = self.create_timer(0.05, self.control_loop)

    def path_callback(self, path_msg):
        """Process navigation path and generate humanoid-appropriate trajectory"""
        # Convert path to footstep plan
        footsteps = self.path_to_footsteps(path_msg)

        # Generate joint trajectory for humanoid locomotion
        trajectory = self.footsteps_to_trajectory(footsteps)

        # Publish trajectory to ROS 2 controllers
        self.joint_trajectory_pub.publish(trajectory)

    def path_to_footsteps(self, path_msg):
        """Convert continuous path to discrete footsteps for bipedal locomotion"""
        footsteps = []

        # Process path points to generate footstep positions
        for i, pose in enumerate(path_msg.poses):
            if i == 0:
                # First step is current position
                footsteps.append(pose)
            else:
                # Calculate if this step is within step size limit
                prev_step = footsteps[-1]
                distance = self.calculate_distance(prev_step.pose.position, pose.pose.position)

                if distance >= self.step_size_limit * 0.8:  # Allow some overlap
                    footsteps.append(pose)

        return footsteps

    def footsteps_to_trajectory(self, footsteps):
        """Convert footsteps to joint trajectory for humanoid robot"""
        trajectory = JointTrajectory()
        trajectory.joint_names = [
            'left_hip_joint', 'left_knee_joint', 'left_ankle_joint',
            'right_hip_joint', 'right_knee_joint', 'right_ankle_joint',
            'left_arm_joint', 'right_arm_joint'  # For balance
        ]

        # Generate trajectory points for each footstep
        for i, footstep in enumerate(footsteps):
            point = JointTrajectoryPoint()

            # Calculate joint positions for this footstep
            joint_positions = self.calculate_joint_positions(footstep, i)
            point.positions = joint_positions

            # Set timing based on walking speed
            time_from_start = RclDuration(seconds=(i + 1) * 0.8)  # 0.8s per step
            point.time_from_start = time_from_start.to_msg()

            trajectory.points.append(point)

        return trajectory

    def calculate_joint_positions(self, footstep, step_index):
        """Calculate joint positions for a given footstep"""
        # Simplified calculation - in practice, this would use inverse kinematics
        positions = [0.0] * 8  # 8 joints for our example

        # Adjust positions based on footstep location and step index
        # This is a simplified example - real implementation would use IK
        positions[0] = 0.1  # left_hip_joint
        positions[1] = -0.3  # left_knee_joint
        positions[2] = 0.2  # left_ankle_joint
        positions[3] = -0.1  # right_hip_joint
        positions[4] = 0.3  # right_knee_joint
        positions[5] = -0.2  # right_ankle_joint

        return positions

    def balance_callback(self, balance_msg):
        """Update balance information from robot sensors"""
        if len(balance_msg.data) >= 2:
            self.current_balance = balance_msg.data[0]  # Center of mass X
            # Additional balance metrics could be in data[1], data[2], etc.

    def control_loop(self):
        """Main control loop for maintaining balance during navigation"""
        # Check if current balance is within acceptable limits
        if abs(self.current_balance) > self.balance_threshold:
            # Issue stabilization commands
            self.stabilize_robot()

    def stabilize_robot(self):
        """Issue commands to stabilize the robot"""
        # Publish stabilization joint commands
        stabilization_msg = JointTrajectory()
        # Implementation would send specific joint positions for balance
        pass

    def calculate_distance(self, pos1, pos2):
        """Calculate 2D distance between two positions"""
        dx = pos1.x - pos2.x
        dy = pos1.y - pos2.y
        return (dx*dx + dy*dy)**0.5

def main(args=None):
    rclpy.init(args=args)
    controller = HumanoidNavigationController()
    rclpy.spin(controller)
    controller.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Advanced Path Planning Techniques for Humanoid Robots

### Footstep Planning Algorithms

For humanoid robots, path planning must consider discrete foot placements:

- **Footstep Grid**: A specialized grid where each cell represents a possible foot placement
- **Stability Constraints**: Each footstep must maintain robot stability
- **Step Size Limits**: Consecutive footsteps must be within reach of the robot
- **Gait Patterns**: Coordination between left and right foot placements

### Terrain Analysis for Bipedal Navigation

Humanoid robots require specialized terrain analysis:

- **Surface Stability**: Ensure ground can support robot weight
- **Slope Analysis**: Avoid surfaces too steep for bipedal locomotion
- **Obstacle Traversal**: Plan paths around obstacles or determine if they can be stepped over
- **Surface Type**: Different walking patterns for different surfaces (grass, concrete, gravel)

### Dynamic Path Adjustment

Humanoid navigation systems should adapt to changing conditions:

- **Real-time Obstacle Avoidance**: Adjust path when new obstacles are detected
- **Balance Recovery**: Modify path if robot loses balance during navigation
- **Terrain Adaptation**: Change gait pattern based on surface conditions
- **Energy Optimization**: Choose paths that minimize energy consumption

## Practical Implementation Example

### Setting Up Nav2 for Humanoid Navigation

Here's a complete example of setting up Nav2 for humanoid navigation:

1. **Install Nav2 packages** with humanoid-specific plugins
2. **Configure costmaps** for humanoid robot dimensions
3. **Set up controllers** for bipedal locomotion
4. **Launch navigation stack** with humanoid parameters

Example launch file for humanoid navigation:
```xml
<launch>
  <!-- Launch Nav2 for humanoid robot -->
  <group>
    <push-ros-namespace namespace="humanoid_robot"/>

    <!-- Localization -->
    <node pkg="nav2_amcl" exec="amcl" name="amcl">
      <param from="$(find-pkg-share humanoid_bringup)/config/amcl_config.yaml"/>
    </node>

    <!-- World model -->
    <node pkg="nav2_map_server" exec="map_server" name="map_server">
      <param name="yaml_filename" value="$(var map_file)"/>
    </node>

    <!-- Planner server -->
    <node pkg="nav2_planner" exec="planner_server" name="planner_server">
      <param from="$(find-pkg-share humanoid_bringup)/config/planner_server_config.yaml"/>
    </node>

    <!-- Controller server -->
    <node pkg="nav2_controller" exec="controller_server" name="controller_server">
      <param from="$(find-pkg-share humanoid_bringup)/config/controller_server_config.yaml"/>
    </node>

    <!-- Behavior tree navigator -->
    <node pkg="nav2_bt_navigator" exec="bt_navigator" name="bt_navigator">
      <param from="$(find-pkg-share humanoid_bringup)/config/bt_navigator_config.yaml"/>
    </node>

    <!-- Lifecycle manager -->
    <node pkg="nav2_lifecycle_manager" exec="lifecycle_manager" name="lifecycle_manager">
      <param name="use_sim_time" value="True"/>
      <param name="autostart" value="True"/>
      <param name="node_names" value="[map_server, planner_server, controller_server, bt_navigator, amcl]"/>
    </node>
  </group>
</launch>
```

### Real-World Humanoid Navigation Scenario

Consider a humanoid robot navigating through an office environment:

**Scenario Requirements**:
- Navigate through doorways and corridors
- Avoid dynamic obstacles (people walking around)
- Maintain balance on various floor surfaces
- Plan paths around furniture and obstacles

**Implementation Approach**:
1. **Environment mapping**: Use Isaac Sim to create detailed office environment
2. **Localization**: Implement VSLAM for accurate position tracking
3. **Path planning**: Generate footstep plans with balance constraints
4. **Execution**: Control legged locomotion with real-time balance adjustment

**Performance Results**:
- Navigation success rate: >90% in controlled office environment
- Average path execution time: 2-3 minutes for typical office route
- Balance maintenance: &lt;5% failure rate during navigation
- Obstacle avoidance: Real-time detection and path replanning

### Testing and Validation

To validate humanoid navigation:

- **Simulation testing**: Test in Isaac Sim or Gazebo with humanoid models
- **Balance monitoring**: Ensure robot maintains stability during navigation
- **Path accuracy**: Verify robot follows planned paths with acceptable precision
- **Obstacle avoidance**: Test navigation around various obstacle types
- **Terrain adaptation**: Validate performance on different surface types

### Performance Monitoring

To monitor and validate navigation performance:

```bash
# Monitor navigation performance
ros2 topic echo /humanoid_robot/odom
ros2 topic echo /humanoid_robot/footstep_plan
ros2 topic echo /balance_feedback

# Visualize navigation in RViz
ros2 run rviz2 rviz2 -d humanoid_nav_config.rviz

# Analyze navigation metrics
ros2 run nav2_util navigation_metrics
```

## Best Practices for Humanoid Navigation

### Safety Considerations

- **Fall prevention**: Implement safety checks to prevent robot falls
- **Emergency stops**: Ensure immediate stopping capability if balance is lost
- **Recovery procedures**: Implement strategies to recover from navigation failures
- **Hardware limits**: Respect joint limits and actuator constraints

### Performance Optimization

- **Computational efficiency**: Optimize algorithms for real-time performance
- **Energy efficiency**: Minimize energy consumption during navigation
- **Stability margins**: Maintain adequate stability margins during movement
- **Path smoothing**: Generate smooth paths that are natural for bipedal locomotion

## Integration with Perception and Simulation Systems

Nav2 integrates seamlessly with the perception and simulation systems covered in the previous chapters of this module to create a complete autonomous navigation solution.

### Integration with Isaac ROS Perception

The localization data from Isaac ROS VSLAM can be used as input to Nav2 for more accurate navigation:

- **Pose estimation**: Isaac ROS provides precise robot pose relative to the map
- **Map updates**: Dynamic mapping information from Isaac ROS enhances Nav2's costmaps
- **Obstacle detection**: Perception results from Isaac ROS feed into Nav2's obstacle avoidance
- **Sensor fusion**: Combined data from multiple Isaac ROS perception nodes improves navigation reliability

### Integration with Isaac Sim

Isaac Sim provides the simulation environment where Nav2 configurations can be tested and validated:

- **Environment simulation**: Complex office, warehouse, or home environments for navigation testing
- **Sensor simulation**: Accurate simulation of cameras, LiDAR, and IMU sensors used by Nav2
- **Physics simulation**: Realistic robot dynamics and interaction with the environment
- **Synthetic data**: Training data for perception systems that support Nav2's operation

### Complete Autonomous Navigation Workflow

The three technologies work together in a cohesive workflow:

1. **Isaac Sim** provides the simulation environment for development and testing
2. **Isaac ROS** processes sensor data to provide perception and localization
3. **Nav2** uses this information to plan and execute navigation paths

This integrated approach enables the development of robust humanoid navigation systems that can be validated in simulation before deployment on real robots.

[← Previous: Isaac ROS for Perception](./isaac-ros-perception.md) | [Next: Module 4 →](../module-4-vla-integration/index.md)