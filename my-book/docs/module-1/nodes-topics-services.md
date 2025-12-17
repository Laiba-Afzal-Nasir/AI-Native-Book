---
sidebar_position: 3
---

# ROS 2 Communication Model: Nodes, Topics, and Services

## Understanding the Communication Model

ROS 2 uses a distributed communication model that allows nodes to communicate with each other through various mechanisms. The primary communication patterns are:

- **Topics**: For asynchronous, publish-subscribe communication
- **Services**: For synchronous, request-reply communication
- **Actions**: For goal-oriented communication with feedback

For humanoid robots, these communication patterns enable the coordination of complex behaviors and the flow of sensor and control data throughout the system.

## Topics and Publishers/Subscribers

### Topics

A **topic** is a named bus over which nodes exchange messages. Topics implement a many-to-many relationship where multiple nodes can publish to the same topic and multiple nodes can subscribe to the same topic.

In humanoid robotics, common topics include:
- Sensor data streams (camera images, IMU data, joint states)
- Control commands (joint positions, velocities, efforts)
- Robot state information (battery levels, system status)

### Publishers and Subscribers

- **Publisher**: A node that sends messages to a topic
- **Subscriber**: A node that receives messages from a topic

Here's an example of implementing a publisher and subscriber in Python:

**Publisher Example:**
```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState

class JointStatePublisher(Node):
    def __init__(self):
        super().__init__('joint_state_publisher')
        self.publisher = self.create_publisher(JointState, 'joint_states', 10)
        timer_period = 0.1  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)

    def timer_callback(self):
        msg = JointState()
        msg.name = ['hip_joint', 'knee_joint', 'ankle_joint']
        msg.position = [0.1, 0.2, 0.3]  # Example positions in radians
        self.publisher.publish(msg)

def main(args=None):
    rclpy.init(args=args)
    node = JointStatePublisher()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```

**Subscriber Example:**
```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState

class JointStateSubscriber(Node):
    def __init__(self):
        super().__init__('joint_state_subscriber')
        self.subscription = self.create_subscription(
            JointState,
            'joint_states',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info(f'Received joint states: {msg.name} -> {msg.position}')

def main(args=None):
    rclpy.init(args=args)
    node = JointStateSubscriber()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```

## Services

Services provide synchronous request-reply communication. A service has:
- **Service Client**: Sends a request and waits for a response
- **Service Server**: Receives requests and sends responses

In humanoid robotics, services might be used for:
- Calibration routines
- Mode switching
- Emergency stop commands
- Configuration updates

**Service Server Example:**
```python
from rclpy.node import Node
from rclpy.action import ActionServer
from example_interfaces.srv import SetBool

class EmergencyStopService(Node):
    def __init__(self):
        super().__init__('emergency_stop_service')
        self.srv = self.create_service(
            SetBool,
            'emergency_stop',
            self.emergency_stop_callback)

    def emergency_stop_callback(self, request, response):
        if request.data:
            self.get_logger().info('Emergency stop activated!')
            # Implement emergency stop logic here
            response.success = True
            response.message = 'Emergency stop activated'
        else:
            self.get_logger().info('Emergency stop deactivated')
            # Implement resume logic here
            response.success = True
            response.message = 'Emergency stop deactivated'
        return response
```

## Bridging Python AI Agents to ROS using rclpy

The `rclpy` library provides the Python API for ROS 2, allowing Python-based AI agents to communicate with the ROS 2 ecosystem. This integration is crucial for humanoid robots where AI algorithms need to interact with the robot's control and sensor systems.

### Key Components of rclpy

1. **Node**: The basic execution unit
2. **Publisher/Subscriber**: For topic-based communication
3. **Client/Server**: For service-based communication
4. **Timer**: For periodic execution
5. **Parameter**: For configuration management

### Example: AI Agent Integration

Here's an example of how an AI agent might integrate with ROS 2:

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from geometry_msgs.msg import Twist
import cv2
import numpy as np

class VisionBasedNavigationAgent(Node):
    def __init__(self):
        super().__init__('vision_navigation_agent')

        # Subscribe to camera feed
        self.image_sub = self.create_subscription(
            Image,
            '/camera/image_raw',
            self.image_callback,
            10)

        # Publisher for velocity commands
        self.cmd_vel_pub = self.create_publisher(Twist, '/cmd_vel', 10)

        # AI processing timer
        self.timer = self.create_timer(0.1, self.ai_processing_callback)

        self.latest_image = None

    def image_callback(self, msg):
        # Convert ROS Image message to OpenCV format
        # (Implementation depends on image encoding)
        self.latest_image = msg  # Store for AI processing

    def ai_processing_callback(self):
        if self.latest_image is not None:
            # Process image with AI algorithm
            cmd_vel = self.process_vision_data(self.latest_image)
            # Publish velocity command
            self.cmd_vel_pub.publish(cmd_vel)

    def process_vision_data(self, image_msg):
        # AI algorithm implementation
        cmd_vel = Twist()
        cmd_vel.linear.x = 0.5  # Example: move forward
        cmd_vel.angular.z = 0.1  # Example: slight turn
        return cmd_vel

def main(args=None):
    rclpy.init(args=args)
    agent = VisionBasedNavigationAgent()
    rclpy.spin(agent)
    agent.destroy_node()
    rclpy.shutdown()
```

This example demonstrates how a Python-based AI agent can subscribe to sensor data (camera images), process it using AI algorithms, and publish control commands to navigate a humanoid robot. The rclpy library seamlessly integrates the AI processing with the ROS 2 communication infrastructure.

## Summary

In this chapter, we've explored the ROS 2 communication model and how to bridge Python AI agents to ROS using rclpy. You've learned about:

- Topics, services, and actions for different communication patterns
- How to implement publishers and subscribers
- How to create service clients and servers
- How to integrate Python AI agents with ROS 2 using rclpy

[← Previous: ROS 2 Fundamentals](./ros2-basics.md) | [Next: URDF Modeling and Python Integration →](./urdf-python-integration.md)