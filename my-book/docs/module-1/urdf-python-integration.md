---
sidebar_position: 4
---

# URDF Modeling and Python ROS Integration

## Introduction to URDF for Humanoid Robots

URDF (Unified Robot Description Format) is an XML format used in ROS to describe robot models. For humanoid robots, URDF is essential for defining:

- **Links**: Rigid parts of the robot (e.g., torso, limbs, head)
- **Joints**: Connections between links that allow motion
- **Sensors**: Camera, IMU, force/torque sensors
- **Actuators**: Motors and servos that control joint movement

A well-structured URDF model is crucial for simulation, visualization, and control of humanoid robots in ROS.

## Links, Joints, Sensors, and Actuators

### Links

A **link** represents a rigid body in the robot. Each link has:

- **Inertial properties**: Mass, center of mass, and inertia matrix
- **Visual properties**: How the link appears in visualization
- **Collision properties**: How the link interacts in collision detection

Example of a link definition:
```xml
<link name="torso">
  <inertial>
    <mass value="5.0"/>
    <origin xyz="0 0 0.1"/>
    <inertia ixx="0.1" ixy="0.0" ixz="0.0" iyy="0.1" iyz="0.0" izz="0.1"/>
  </inertial>
  <visual>
    <origin xyz="0 0 0.1"/>
    <geometry>
      <box size="0.2 0.2 0.4"/>
    </geometry>
    <material name="blue">
      <color rgba="0 0 1 1"/>
    </material>
  </visual>
  <collision>
    <origin xyz="0 0 0.1"/>
    <geometry>
      <box size="0.2 0.2 0.4"/>
    </geometry>
  </collision>
</link>
```

### Joints

A **joint** connects two links and defines how they can move relative to each other. Common joint types for humanoid robots:

- **Revolute**: Rotational joint with limited range (e.g., elbow, knee)
- **Continuous**: Rotational joint without limits (e.g., shoulder)
- **Prismatic**: Linear sliding joint
- **Fixed**: No movement (used for attaching sensors)

Example of a joint definition:
```xml
<joint name="hip_joint" type="revolute">
  <parent link="torso"/>
  <child link="thigh"/>
  <origin xyz="0 0.1 -0.3" rpy="0 0 0"/>
  <axis xyz="0 0 1"/>
  <limit lower="-1.57" upper="1.57" effort="100" velocity="1"/>
</joint>
```

### Sensors and Actuators

URDF can also define sensors and actuators using special tags or Gazebo extensions. These are important for simulation and control.

## URDF Integration with ROS 2 Controllers

To integrate URDF models with ROS 2 controllers, several components work together:

### Robot State Publisher

The `robot_state_publisher` node reads the URDF and uses joint position data to compute the 3D poses of each link in the robot. This is essential for visualization and for algorithms that need to know the robot's configuration.

### Joint State Publisher

The `joint_state_publisher` provides joint position information for static joints or allows GUI control of joint positions.

### Controller Manager

ROS 2 Control provides a framework for controlling robot joints. Controllers can be loaded for:
- Position control
- Velocity control
- Effort control
- Joint trajectory control

## Practical Example: Humanoid Robot URDF with Python Integration

Here's an example of how to work with URDF models in Python using ROS 2:

**Python Node for URDF Processing:**
```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState
from tf2_ros import TransformBroadcaster
from geometry_msgs.msg import TransformStamped
import math

class HumanoidURDFController(Node):
    def __init__(self):
        super().__init__('humanoid_urdf_controller')

        # Publisher for joint states
        self.joint_state_publisher = self.create_publisher(
            JointState, 'joint_states', 10)

        # Transform broadcaster for TF tree
        self.tf_broadcaster = TransformBroadcaster(self)

        # Timer for publishing joint states
        self.timer = self.create_timer(0.05, self.publish_joint_states)

        # Initialize joint positions
        self.joint_names = [
            'hip_joint', 'knee_joint', 'ankle_joint',
            'shoulder_joint', 'elbow_joint'
        ]
        self.joint_positions = [0.0] * len(self.joint_names)

        # Example: simulate walking motion
        self.time = 0.0

    def publish_joint_states(self):
        # Create joint state message
        msg = JointState()
        msg.name = self.joint_names
        msg.position = self.joint_positions

        # Update time for animation
        self.time += 0.05

        # Example: create a simple walking gait pattern
        self.joint_positions[0] = 0.2 * math.sin(self.time)  # hip
        self.joint_positions[1] = 0.3 * math.sin(self.time * 2)  # knee
        self.joint_positions[2] = 0.1 * math.sin(self.time * 1.5)  # ankle

        msg.header.stamp = self.get_clock().now().to_msg()
        msg.header.frame_id = 'base_link'

        self.joint_state_publisher.publish(msg)

        # Broadcast transforms
        self.broadcast_transforms()

    def broadcast_transforms(self):
        # In a real implementation, you would calculate transforms
        # based on the URDF kinematic chain and current joint positions
        pass

def main(args=None):
    rclpy.init(args=args)
    node = HumanoidURDFController()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```

## Integration with Simulators

URDF models integrate with simulators like Gazebo through:

1. **Gazebo plugins**: Special tags in URDF that define physics properties and sensor interfaces
2. **ROS 2 control interfaces**: For commanding joint positions, velocities, or efforts
3. **Sensor interfaces**: For reading simulated sensor data

Example Gazebo plugin in URDF:
```xml
<gazebo reference="thigh">
  <material>Gazebo/Blue</material>
</gazebo>

<gazebo>
  <plugin name="joint_state_publisher" filename="libgazebo_ros_joint_state_publisher.so">
    <joint_name>hip_joint</joint_name>
  </plugin>
</gazebo>
```

## Best Practices for URDF in Humanoid Robots

1. **Accurate inertial properties**: Properly calculated mass and inertia are crucial for simulation
2. **Realistic joint limits**: Set appropriate limits based on physical constraints
3. **Proper kinematic chain**: Ensure the URDF represents the actual robot structure
4. **Collision avoidance**: Define collision properties to prevent self-collision in simulation
5. **Visualization**: Use appropriate visual properties for debugging and presentation

The integration of URDF models with Python ROS nodes enables sophisticated control of humanoid robots, allowing AI algorithms to work with accurate robot models for planning, simulation, and real-world control.

## Summary

In this chapter, we've covered URDF modeling for humanoid robots and its integration with Python ROS. You've learned about:

- The structure of URDF files: links, joints, sensors, and actuators
- How to integrate URDF models with ROS 2 controllers
- How to work with URDF models in Python using ROS 2
- Best practices for URDF in humanoid robots

[← Previous: ROS 2 Communication Model](./nodes-topics-services.md)