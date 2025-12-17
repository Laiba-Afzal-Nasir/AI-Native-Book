---
sidebar_position: 3
title: 'Cognitive Planning with LLMs'
---

# Cognitive Planning with LLMs

[Previous: Voice-to-Action with OpenAI Whisper](./voice-to-action.md) | [Next: Capstone: Autonomous Humanoid](./capstone-autonomous-humanoid.md)

## Introduction to Cognitive Planning

Cognitive planning is the process of translating high-level natural language commands into detailed, executable action sequences for robotic systems. This capability enables robots to understand complex, abstract instructions and break them down into specific, low-level actions that can be executed using ROS 2.

The cognitive planning process involves several key stages:
- Natural language understanding (NLU) to interpret user intent
- Task decomposition into manageable subtasks
- Action sequence generation based on available capabilities
- Execution planning with consideration of environmental constraints
- Monitoring and adaptation during execution

## Translation of Natural Language to ROS 2 Action Sequences

The core challenge in cognitive planning is converting natural language into structured action sequences that can be executed by robotic systems. This requires:

### Natural Language Processing Pipeline

1. **Command Understanding**: Extract intent and entities from natural language
2. **Semantic Mapping**: Map concepts to robot capabilities
3. **Action Sequencing**: Generate ordered sequence of executable actions
4. **Constraint Checking**: Verify feasibility given environmental and robot constraints

### Implementation Example

```python
import openai
import json
from typing import List, Dict, Any
import rospy
from std_msgs.msg import String
from geometry_msgs.msg import Pose

class CognitivePlanner:
    def __init__(self):
        # Initialize OpenAI client
        self.client = openai.OpenAI()  # Assumes API key is set in environment

        # Define robot capabilities
        self.robot_capabilities = [
            "navigation",
            "object_manipulation",
            "grasping",
            "object_detection",
            "speech_synthesis"
        ]

        # Define available ROS 2 actions
        self.available_actions = [
            "move_to_location",
            "pick_up_object",
            "place_object",
            "detect_objects",
            "speak_response",
            "wait_duration"
        ]

        # Publisher for action sequences
        self.action_pub = rospy.Publisher('/planned_actions', String, queue_size=10)

    def plan_from_natural_language(self, command: str) -> List[Dict[str, Any]]:
        """
        Generate action sequence from natural language command
        """
        # Create a structured prompt for the LLM
        prompt = f"""
        You are a cognitive planning system for a humanoid robot.
        Convert the following natural language command into a sequence of executable actions.

        Robot capabilities: {', '.join(self.robot_capabilities)}
        Available actions: {', '.join(self.available_actions)}

        Command: "{command}"

        Return a JSON list of actions in the following format:
        [
            {{
                "action": "action_name",
                "parameters": {{
                    "param_name": "param_value"
                }},
                "description": "Brief description of what this action does"
            }}
        ]

        The actions should be ordered logically to accomplish the goal.
        Only use actions from the available actions list.
        """

        try:
            response = self.client.chat.completions.create(
                model="gpt-3.5-turbo",
                messages=[{"role": "user", "content": prompt}],
                temperature=0.1,  # Low temperature for consistent, predictable output
                max_tokens=1000
            )

            # Extract and parse the JSON response
            response_text = response.choices[0].message.content.strip()

            # Remove any markdown formatting if present
            if response_text.startswith("```json"):
                response_text = response_text[7:]  # Remove ```json
            if response_text.endswith("```"):
                response_text = response_text[:-3]  # Remove ```

            action_sequence = json.loads(response_text)
            return action_sequence

        except json.JSONDecodeError as e:
            rospy.logerr(f"Failed to parse LLM response as JSON: {e}")
            return self.fallback_plan(command)
        except Exception as e:
            rospy.logerr(f"Error in cognitive planning: {e}")
            return self.fallback_plan(command)

    def fallback_plan(self, command: str) -> List[Dict[str, Any]]:
        """
        Fallback planning in case LLM fails
        """
        # Simple fallback based on keywords
        command_lower = command.lower()

        if any(keyword in command_lower for keyword in ['go to', 'move to', 'navigate to']):
            return [{
                "action": "move_to_location",
                "parameters": {"location": "default"},
                "description": "Move to specified location"
            }]
        elif any(keyword in command_lower for keyword in ['pick up', 'grasp', 'get']):
            return [{
                "action": "pick_up_object",
                "parameters": {"object": "default"},
                "description": "Pick up specified object"
            }]
        else:
            return [{
                "action": "speak_response",
                "parameters": {"text": f"I don't understand the command: {command}"},
                "description": "Speak response to user"
            }]

    def execute_action_sequence(self, action_sequence: List[Dict[str, Any]]):
        """
        Execute the planned action sequence
        """
        for action in action_sequence:
            rospy.loginfo(f"Executing action: {action['description']}")

            # Publish action to ROS 2 system
            action_json = json.dumps(action)
            self.action_pub.publish(action_json)

            # Wait for action completion (simplified)
            rospy.sleep(1.0)  # In practice, this would wait for action completion

# Example usage
def example_usage():
    rospy.init_node('cognitive_planner_example')
    planner = CognitivePlanner()

    # Example commands
    commands = [
        "Go to the kitchen and bring me a red cup",
        "Navigate to the living room and turn on the light",
        "Find the blue ball and place it on the table"
    ]

    for command in commands:
        print(f"Command: {command}")
        action_sequence = planner.plan_from_natural_language(command)

        print("Generated action sequence:")
        for i, action in enumerate(action_sequence, 1):
            print(f"  {i}. {action['description']}")
            print(f"     Action: {action['action']}")
            print(f"     Parameters: {action['parameters']}")
        print()
```

## Task Decomposition Strategies

Task decomposition is crucial for breaking down complex commands into manageable subtasks. Several strategies can be employed:

### Hierarchical Task Networks (HTN)

This approach decomposes high-level tasks into subtasks in a hierarchical manner:

```python
class HTNPlanner:
    def __init__(self):
        self.task_networks = {
            "fetch_object": [
                {"action": "navigate_to_location", "param": "object_location"},
                {"action": "detect_object", "param": "object_name"},
                {"action": "pick_up_object", "param": "object_name"},
                {"action": "navigate_to_location", "param": "delivery_location"},
                {"action": "place_object", "param": "object_name"}
            ],
            "navigate_and_report": [
                {"action": "navigate_to_location", "param": "target_location"},
                {"action": "detect_objects", "param": "target_location"},
                {"action": "speak_response", "param": "report_text"}
            ]
        }

    def decompose_task(self, task_name: str, params: Dict[str, Any]) -> List[Dict[str, Any]]:
        """
        Decompose a high-level task into subtasks
        """
        if task_name in self.task_networks:
            # Replace parameters in the task network
            subtasks = []
            for subtask in self.task_networks[task_name]:
                subtask_copy = subtask.copy()

                # Replace parameter placeholders with actual values
                if subtask_copy["param"] in params:
                    subtask_copy["param"] = params[subtask_copy["param"]]
                elif subtask_copy["param"] == "object_location" and "object_location" in params:
                    subtask_copy["param"] = params["object_location"]

                subtasks.append(subtask_copy)

            return subtasks
        else:
            # Use LLM for unknown task types
            return self.llm_decompose_task(task_name, params)

    def llm_decompose_task(self, task_name: str, params: Dict[str, Any]) -> List[Dict[str, Any]]:
        """
        Use LLM to decompose unknown task types
        """
        prompt = f"""
        Decompose the following task into subtasks:
        Task: {task_name}
        Parameters: {params}

        Return a list of subtasks with action names and parameters.
        """

        # Implementation would call LLM here
        # For now, return empty list
        return []
```

### Goal-Based Planning

This strategy focuses on achieving specific goals by working backward from the desired state:

```python
class GoalBasedPlanner:
    def __init__(self):
        self.robot_state = {}  # Current state of the robot
        self.world_state = {}  # Current state of the world

    def plan_to_goal(self, goal_state: Dict[str, Any]) -> List[Dict[str, Any]]:
        """
        Plan actions to achieve the goal state
        """
        # Simplified goal-based planning
        # In practice, this would use more sophisticated algorithms like STRIPS

        actions = []

        # Example: if goal is to have an object, plan to pick it up
        if "holding_object" in goal_state:
            # Check if robot is already holding the object
            if not self.is_holding_object(goal_state["holding_object"]):
                # Plan to navigate to object and pick it up
                actions.extend([
                    {
                        "action": "navigate_to_location",
                        "parameters": {"location": self.get_object_location(goal_state["holding_object"])},
                        "description": f"Navigate to {goal_state['holding_object']} location"
                    },
                    {
                        "action": "pick_up_object",
                        "parameters": {"object": goal_state["holding_object"]},
                        "description": f"Pick up {goal_state['holding_object']}"
                    }
                ])

        # Example: if goal is to be at location, plan to navigate there
        if "at_location" in goal_state:
            if not self.is_at_location(goal_state["at_location"]):
                actions.append({
                    "action": "navigate_to_location",
                    "parameters": {"location": goal_state["at_location"]},
                    "description": f"Navigate to {goal_state['at_location']}"
                })

        return actions

    def is_holding_object(self, obj_name: str) -> bool:
        """Check if robot is currently holding the object"""
        return self.robot_state.get("holding", None) == obj_name

    def is_at_location(self, location: str) -> bool:
        """Check if robot is currently at the location"""
        return self.robot_state.get("location", None) == location

    def get_object_location(self, obj_name: str) -> str:
        """Get the location of an object"""
        # Implementation would look up object location
        return self.world_state.get(f"{obj_name}_location", "unknown")
```

### LLM Integration Patterns

Modern cognitive planning systems often combine traditional planning approaches with LLMs for enhanced flexibility:

```python
class HybridPlanner:
    def __init__(self):
        self.llm_planner = CognitivePlanner()
        self.hierarchical_planner = HTNPlanner()
        self.goal_planner = GoalBasedPlanner()

        # Confidence thresholds for different planning approaches
        self.confidence_thresholds = {
            "hierarchical": 0.8,
            "goal_based": 0.7,
            "llm": 0.5
        }

    def plan_command(self, command: str) -> List[Dict[str, Any]]:
        """
        Plan a command using the most appropriate planning approach
        """
        # First, try to classify the command type
        command_type = self.classify_command(command)

        if command_type == "known_hierarchical":
            # Use hierarchical planning for known task types
            return self.hierarchical_planner.decompose_task(
                command_type, self.extract_params(command)
            )
        elif command_type == "goal_oriented":
            # Use goal-based planning for goal-oriented commands
            goal = self.extract_goal(command)
            return self.goal_planner.plan_to_goal(goal)
        else:
            # Use LLM planning for complex or unknown commands
            return self.llm_planner.plan_from_natural_language(command)

    def classify_command(self, command: str) -> str:
        """
        Classify command type to select appropriate planning approach
        """
        command_lower = command.lower()

        # Known hierarchical task patterns
        hierarchical_patterns = [
            "fetch.*and.*bring",
            "go.*and.*turn.*on",
            "find.*and.*place"
        ]

        for pattern in hierarchical_patterns:
            if re.search(pattern, command_lower):
                return "known_hierarchical"

        # Goal-oriented patterns
        goal_patterns = [
            "i want.*at.*location",
            "i need.*to.*be.*at",
            "move.*to"
        ]

        for pattern in goal_patterns:
            if re.search(pattern, command_lower):
                return "goal_oriented"

        # Default to LLM for complex commands
        return "llm"

    def extract_params(self, command: str) -> Dict[str, Any]:
        """
        Extract parameters from command
        """
        # Implementation would extract relevant parameters
        return {"command": command}

    def extract_goal(self, command: str) -> Dict[str, Any]:
        """
        Extract goal from command
        """
        # Implementation would extract goal state
        return {"command": command}
```

## Code Examples and Implementation Details

### Complete Cognitive Planning Node

```python
#!/usr/bin/env python3

import rospy
import json
from std_msgs.msg import String
from sensor_msgs.msg import JointState
from geometry_msgs.msg import Pose
import openai
import re

class CognitivePlanningNode:
    def __init__(self):
        rospy.init_node('cognitive_planning_node')

        # Initialize planners
        self.hybrid_planner = HybridPlanner()

        # Publishers and subscribers
        self.command_sub = rospy.Subscriber('/natural_language_command', String, self.command_callback)
        self.action_pub = rospy.Publisher('/planned_actions', String, queue_size=10)
        self.status_pub = rospy.Publisher('/cognitive_planning_status', String, queue_size=10)

        # Current plan tracking
        self.current_plan = []
        self.current_step = 0

        rospy.loginfo("Cognitive Planning Node initialized")

    def command_callback(self, msg):
        """
        Handle incoming natural language commands
        """
        command = msg.data
        rospy.loginfo(f"Received command: {command}")

        # Update status
        self.status_pub.publish(f"Planning for command: {command}")

        try:
            # Generate plan using cognitive planner
            action_sequence = self.hybrid_planner.plan_command(command)

            if action_sequence:
                # Store and execute the plan
                self.current_plan = action_sequence
                self.current_step = 0

                rospy.loginfo(f"Generated plan with {len(action_sequence)} actions")

                # Execute the plan
                self.execute_plan()
            else:
                rospy.logerr("Failed to generate plan for command")
                self.status_pub.publish("Failed to generate plan")

        except Exception as e:
            rospy.logerr(f"Error processing command: {e}")
            self.status_pub.publish(f"Error: {str(e)}")

    def execute_plan(self):
        """
        Execute the current plan step by step
        """
        for i, action in enumerate(self.current_plan):
            rospy.loginfo(f"Executing step {i+1}/{len(self.current_plan)}: {action['description']}")

            # Publish action for execution
            action_json = json.dumps({
                "step": i + 1,
                "total_steps": len(self.current_plan),
                "action": action
            })

            self.action_pub.publish(action_json)

            # Wait for action completion
            # In practice, this would wait for action completion feedback
            rospy.sleep(2.0)  # Placeholder for action completion

        rospy.loginfo("Plan execution completed")
        self.status_pub.publish("Plan execution completed")

    def run(self):
        """
        Run the cognitive planning node
        """
        rospy.spin()

if __name__ == '__main__':
    try:
        node = CognitivePlanningNode()
        node.run()
    except rospy.ROSInterruptException:
        rospy.loginfo("Cognitive Planning Node terminated")
```

### Configuration and Tuning

The cognitive planning system can be configured with various parameters:

```python
class CognitivePlannerConfig:
    # LLM configuration
    LLM_MODEL = "gpt-3.5-turbo"  # or "gpt-4" for better performance
    LLM_TEMPERATURE = 0.1  # Lower for more consistent output
    LLM_MAX_TOKENS = 1000

    # Planning parameters
    CONFIDENCE_THRESHOLD = 0.7
    MAX_PLAN_LENGTH = 20  # Maximum number of actions in a plan
    PLAN_TIMEOUT = 30.0  # Seconds before plan times out

    # ROS parameters
    COMMAND_TOPIC = "/natural_language_command"
    ACTION_TOPIC = "/planned_actions"
    STATUS_TOPIC = "/cognitive_planning_status"
    FEEDBACK_TOPIC = "/action_feedback"

    # Planning strategies
    ENABLE_HIERARCHICAL_PLANNING = True
    ENABLE_GOAL_BASED_PLANNING = True
    ENABLE_LLM_PLANNING = True
```

## Troubleshooting and Best Practices

### Common Issues and Solutions

1. **LLM Hallucination**:
   - Always validate generated action sequences against available capabilities
   - Use structured prompts with explicit constraints
   - Implement fallback planning for unrecognized commands
   - Use lower temperature settings for more consistent output

2. **Complex Command Handling**:
   - Break down complex commands into simpler subtasks
   - Use multiple planning strategies in combination
   - Implement iterative refinement of plans
   - Provide feedback when commands are ambiguous

3. **Performance Issues**:
   - Cache frequently used plans
   - Use simpler planning approaches when possible
   - Implement plan pre-computation for common commands
   - Consider edge computing for faster response

### Best Practices

1. **Always validate plans** before execution to ensure safety
2. **Provide clear feedback** to users about plan generation and execution status
3. **Implement graceful degradation** when LLM services are unavailable
4. **Log all planning decisions** for debugging and analysis
5. **Test with diverse natural language inputs** to ensure robustness
6. **Use structured prompts** to guide LLM behavior consistently
7. **Implement plan monitoring** to detect and handle execution failures
8. **Consider privacy implications** when sending commands to external LLM services

### Safety Considerations

```python
def validate_action_sequence(self, action_sequence: List[Dict[str, Any]]) -> bool:
    """
    Validate action sequence for safety before execution
    """
    for action in action_sequence:
        # Check if action is in allowed list
        if action["action"] not in self.allowed_actions:
            rospy.logerr(f"Invalid action: {action['action']}")
            return False

        # Check for potentially dangerous parameters
        if action["action"] == "move_to_location":
            location = action["parameters"].get("location", "")
            if not self.is_safe_location(location):
                rospy.logerr(f"Unsafe location: {location}")
                return False

    return True

def is_safe_location(self, location: str) -> bool:
    """
    Check if a location is safe for robot navigation
    """
    # Implementation would check against known safe locations
    unsafe_locations = ["restricted_area", "danger_zone"]
    return location not in unsafe_locations
```

This chapter demonstrates how to implement cognitive planning with LLMs, covering the translation of natural language to ROS 2 action sequences, task decomposition strategies, and practical implementation details for robotic systems.

## Summary

This chapter covered cognitive planning with large language models, including:
- Translation of natural language commands to ROS 2 action sequences
- Task decomposition strategies for complex commands
- LLM integration patterns for flexible planning
- Implementation details and best practices for safe operation

[Previous: Voice-to-Action with OpenAI Whisper](./voice-to-action.md) | [Next: Capstone: Autonomous Humanoid](./capstone-autonomous-humanoid.md)