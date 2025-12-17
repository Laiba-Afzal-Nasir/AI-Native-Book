---
sidebar_position: 2
---

# ROS 2 Fundamentals for Physical AI

## The Role of ROS 2 in Humanoid Robotics

The Robot Operating System 2 (ROS 2) serves as a middleware framework that provides services designed for a heterogeneous computer cluster in support of building robotics applications. In the context of humanoid robotics, ROS 2 plays a crucial role as the "nervous system" of the robot, enabling:

- **Communication**: Facilitating message passing between different software components
- **Hardware Abstraction**: Providing a consistent interface to various sensors and actuators
- **Device Drivers**: Standardized interfaces for different hardware components
- **Visualization Tools**: For monitoring and debugging robot behavior
- **Package Management**: Organizing and managing robot software components

For humanoid robots specifically, ROS 2 enables the coordination of complex multi-joint systems, sensor fusion from various sources (cameras, IMUs, force sensors), and the integration of AI algorithms for perception, planning, and control.

## Core Architecture: Nodes, DDS, and Executors

### Nodes

In ROS 2, a **node** is a process that performs computation. Nodes are the fundamental unit of executable code in ROS. Each node typically performs a specific task such as:

- Controlling a specific sensor or actuator
- Processing sensor data
- Implementing a control algorithm
- Providing a user interface

Nodes communicate with each other through topics, services, and actions. In humanoid robotics, you might have nodes for:
- Joint controllers
- Sensor data processing
- Perception algorithms
- Motion planning
- High-level behavior control

### DDS (Data Distribution Service)

DDS is the middleware layer that ROS 2 uses for communication. It provides:

- **Publish/Subscribe Pattern**: For asynchronous communication via topics
- **Request/Reply Pattern**: For synchronous communication via services
- **Quality of Service (QoS)**: Configurable policies for reliability, latency, etc.
- **Discovery**: Automatic discovery of nodes in the system

DDS is particularly important for humanoid robots because it handles the real-time requirements and can manage the high volume of sensor and control data that these complex systems generate.

### Executors

An **executor** manages the execution of callbacks from one or more nodes. It handles:
- Spinning nodes to process incoming messages
- Managing threading and concurrency
- Coordinating between different nodes

Common executor types include:
- **Single-threaded executor**: All callbacks run in the same thread
- **Multi-threaded executor**: Callbacks run in different threads
- **Static single-threaded executor**: Optimized single-threaded executor

## Practical Example

Here's a simple example of a ROS 2 node in Python that could be used in a humanoid robot:

```python
import rclpy
from rclpy.node import Node

class JointController(Node):
    def __init__(self):
        super().__init__('joint_controller')
        # Create a publisher for joint commands
        self.publisher = self.create_publisher(JointState, 'joint_commands', 10)

        # Create a timer to periodically publish data
        timer_period = 0.1  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)

    def timer_callback(self):
        msg = JointState()
        msg.name = ['hip_joint', 'knee_joint', 'ankle_joint']
        msg.position = [0.0, 0.0, 0.0]  # Current positions
        self.publisher.publish(msg)

def main(args=None):
    rclpy.init(args=args)
    joint_controller = JointController()
    rclpy.spin(joint_controller)
    joint_controller.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

This example demonstrates the basic structure of a ROS 2 node that could control joints in a humanoid robot. The node publishes joint state information at a regular interval, which could be used by other nodes in the system for coordination and control.

## Summary

In this chapter, we've covered the fundamentals of ROS 2 in the context of humanoid robotics. You've learned about:

- The role of ROS 2 as middleware for humanoid robot control
- The core architecture components: nodes, DDS, and executors
- How these components work together to enable complex robotic systems

[Next: ROS 2 Communication Model →](./nodes-topics-services.md)