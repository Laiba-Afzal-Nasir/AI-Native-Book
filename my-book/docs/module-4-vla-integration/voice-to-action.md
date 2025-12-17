---
sidebar_position: 2
title: 'Voice-to-Action with OpenAI Whisper'
---

# Voice-to-Action with OpenAI Whisper

## Introduction to Voice Command Processing

Voice command processing is a fundamental capability that enables human-robot interaction through natural speech. This chapter covers the implementation of voice-to-action systems that convert spoken commands into executable robot actions using OpenAI Whisper for speech recognition and ROS 2 for action execution.

Voice command processing involves several key components:
- Audio input capture and preprocessing
- Speech-to-text conversion using Whisper
- Natural language understanding
- Command mapping to robot actions
- Action execution and feedback

## OpenAI Whisper Integration

OpenAI Whisper is a state-of-the-art speech recognition model that can convert spoken language into text with high accuracy. To integrate Whisper into your robotics system:

### Installation and Setup

First, install the required dependencies:

```bash
pip install openai-whisper
pip install torch
```

### Basic Whisper Implementation

Here's a basic implementation of Whisper for real-time voice command processing:

```python
import whisper
import pyaudio
import wave
import numpy as np
import rospy
from std_msgs.msg import String

class VoiceCommandProcessor:
    def __init__(self):
        # Load the Whisper model
        self.model = whisper.load_model("base")

        # Initialize audio parameters
        self.chunk = 1024
        self.format = pyaudio.paInt16
        self.channels = 1
        self.rate = 44100
        self.record_seconds = 5

        # Initialize ROS publisher for commands
        self.command_pub = rospy.Publisher('/voice_command', String, queue_size=10)

        # Initialize PyAudio
        self.audio = pyaudio.PyAudio()

    def record_audio(self):
        """Record audio from microphone"""
        stream = self.audio.open(format=self.format,
                                channels=self.channels,
                                rate=self.rate,
                                input=True,
                                frames_per_buffer=self.chunk)

        print("Recording...")
        frames = []

        for i in range(0, int(self.rate / self.chunk * self.record_seconds)):
            data = stream.read(self.chunk)
            frames.append(data)

        print("Finished recording")

        stream.stop_stream()
        stream.close()

        return frames

    def transcribe_audio(self, frames):
        """Transcribe recorded audio using Whisper"""
        # Save frames to temporary WAV file
        wf = wave.open("temp_audio.wav", 'wb')
        wf.setnchannels(self.channels)
        wf.setsampwidth(self.audio.get_sample_size(self.format))
        wf.setframerate(self.rate)
        wf.writeframes(b''.join(frames))
        wf.close()

        # Transcribe the audio
        result = self.model.transcribe("temp_audio.wav")
        return result["text"]

    def process_voice_command(self):
        """Process a single voice command"""
        frames = self.record_audio()
        transcription = self.transcribe_audio(frames)

        # Publish the transcription as a command
        self.command_pub.publish(transcription)
        return transcription

if __name__ == "__main__":
    rospy.init_node('voice_command_processor')
    processor = VoiceCommandProcessor()

    while not rospy.is_shutdown():
        command = processor.process_voice_command()
        print(f"Transcribed command: {command}")
        rospy.sleep(1)
```

## Converting Voice Commands to ROS 2 Tasks

Once the voice command is transcribed, it needs to be converted into actionable ROS 2 tasks. This involves:

1. Command parsing and interpretation
2. Mapping to specific ROS 2 actions
3. Executing the appropriate robot behaviors

### Command Parsing Example

```python
import re

class CommandInterpreter:
    def __init__(self):
        self.command_patterns = {
            'move_forward': r'go forward|move forward|move ahead|go ahead',
            'move_backward': r'go backward|move backward|go back|move back',
            'turn_left': r'turn left|rotate left|go left',
            'turn_right': r'turn right|rotate right|go right',
            'stop': r'stop|halt|pause|freeze',
            'move_to': r'go to (.+)|move to (.+)|navigate to (.+)',
            'pick_up': r'pick up (.+)|grasp (.+)|grab (.+)',
            'drop': r'drop (.+)|release (.+)|put down (.+)'
        }

    def parse_command(self, text):
        """Parse the transcribed text and return command type and parameters"""
        text = text.lower().strip()

        for command_type, pattern in self.command_patterns.items():
            match = re.search(pattern, text)
            if match:
                if command_type == 'move_to':
                    location = match.group(1) if match.group(1) else match.group(2) if match.group(2) else match.group(3)
                    return {'type': command_type, 'location': location}
                elif command_type in ['pick_up', 'drop']:
                    object_name = match.group(1) if match.group(1) else match.group(2) if match.group(2) else match.group(3)
                    return {'type': command_type, 'object': object_name}
                else:
                    return {'type': command_type}

        return {'type': 'unknown', 'text': text}

# Integration with the voice command processor
class VoiceCommandProcessor:
    def __init__(self):
        # ... previous initialization code ...
        self.interpreter = CommandInterpreter()

    def process_voice_command(self):
        """Process a single voice command and execute corresponding action"""
        frames = self.record_audio()
        transcription = self.transcribe_audio(frames)

        # Interpret the command
        command = self.interpreter.parse_command(transcription)

        # Execute the appropriate action based on the command
        self.execute_command(command)

        return command

    def execute_command(self, command):
        """Execute the parsed command as a ROS 2 action"""
        command_type = command['type']

        if command_type == 'move_forward':
            self.move_robot(0.5, 0.0, 0.0)  # Move forward at 0.5 m/s
        elif command_type == 'move_backward':
            self.move_robot(-0.5, 0.0, 0.0)  # Move backward at 0.5 m/s
        elif command_type == 'turn_left':
            self.rotate_robot(0.5)  # Rotate left at 0.5 rad/s
        elif command_type == 'turn_right':
            self.rotate_robot(-0.5)  # Rotate right at 0.5 rad/s
        elif command_type == 'stop':
            self.stop_robot()
        elif command_type == 'move_to':
            self.navigate_to_location(command['location'])
        elif command_type == 'pick_up':
            self.pick_up_object(command['object'])
        elif command_type == 'drop':
            self.drop_object(command['object'])
        else:
            print(f"Unknown command: {command}")

    def move_robot(self, linear_x, linear_y, angular_z):
        """Move the robot with specified velocities"""
        # Implementation would publish to cmd_vel topic
        pass

    def rotate_robot(self, angular_velocity):
        """Rotate the robot at specified angular velocity"""
        # Implementation would publish to cmd_vel topic
        pass

    def stop_robot(self):
        """Stop the robot"""
        # Implementation would publish zero velocities
        pass

    def navigate_to_location(self, location):
        """Navigate to specified location"""
        # Implementation would use navigation stack
        pass

    def pick_up_object(self, object_name):
        """Pick up specified object"""
        # Implementation would use manipulation stack
        pass

    def drop_object(self, object_name):
        """Drop the object"""
        # Implementation would use manipulation stack
        pass
```

## Basic Pipeline Setup

The complete voice-to-action pipeline consists of the following components:

1. **Audio Input**: Capture audio from microphone
2. **Preprocessing**: Normalize and prepare audio for processing
3. **Speech Recognition**: Convert speech to text using Whisper
4. **Natural Language Processing**: Interpret the command
5. **Action Mapping**: Map to specific robot actions
6. **Execution**: Execute the robot behavior
7. **Feedback**: Provide confirmation to the user

### Complete Pipeline Example

```python
import rospy
import threading
import time
from std_msgs.msg import String

class VoiceToActionPipeline:
    def __init__(self):
        rospy.init_node('voice_to_action_pipeline')

        # Initialize components
        self.processor = VoiceCommandProcessor()
        self.interpreter = CommandInterpreter()

        # Publishers for feedback
        self.feedback_pub = rospy.Publisher('/voice_feedback', String, queue_size=10)
        self.status_pub = rospy.Publisher('/voice_status', String, queue_size=10)

        # Configuration
        self.listening_interval = 5.0  # seconds between listening attempts
        self.confidence_threshold = 0.7  # minimum confidence for command execution

        print("Voice-to-Action pipeline initialized")

    def run_pipeline(self):
        """Run the continuous voice-to-action pipeline"""
        rate = rospy.Rate(0.2)  # Listen every 5 seconds (1/5 Hz)

        while not rospy.is_shutdown():
            try:
                # Listen for command
                self.status_pub.publish("Listening for voice command...")

                # Process the voice command
                command = self.processor.process_voice_command()

                if command['type'] != 'unknown':
                    self.status_pub.publish(f"Executing command: {command['type']}")
                    print(f"Executing command: {command}")

                    # Provide feedback
                    feedback_msg = f"Command '{command['type']}' received and executed"
                    self.feedback_pub.publish(feedback_msg)
                else:
                    self.status_pub.publish("Unknown command, please try again")
                    print("Unknown command, please try again")

            except Exception as e:
                error_msg = f"Error in voice-to-action pipeline: {str(e)}"
                self.status_pub.publish(error_msg)
                print(error_msg)

            rate.sleep()

if __name__ == "__main__":
    pipeline = VoiceToActionPipeline()
    try:
        pipeline.run_pipeline()
    except rospy.ROSInterruptException:
        print("Voice-to-action pipeline interrupted")
```

## Code Examples and Implementation Details

### Configuration Parameters

The voice-to-action system can be configured with various parameters:

```python
class VoiceConfig:
    # Audio parameters
    SAMPLE_RATE = 44100
    CHUNK_SIZE = 1024
    CHANNELS = 1
    FORMAT = pyaudio.paInt16

    # Whisper model parameters
    WHISPER_MODEL = "base"  # Options: tiny, base, small, medium, large
    LANGUAGE = "en"  # Language code for better accuracy

    # Command processing parameters
    CONFIDENCE_THRESHOLD = 0.7
    MAX_COMMAND_LENGTH = 100  # Maximum characters in command
    LISTENING_TIMEOUT = 5.0  # Seconds to listen for command

    # ROS parameters
    COMMAND_TOPIC = "/voice_commands"
    FEEDBACK_TOPIC = "/voice_feedback"
    STATUS_TOPIC = "/voice_status"
```

### Error Handling and Validation

```python
def validate_command(self, command):
    """Validate the command before execution"""
    if not command or command['type'] == 'unknown':
        return False, "Command not recognized"

    # Additional validation can be added here
    # For example, check if requested location exists
    if command['type'] == 'move_to':
        if not self.is_valid_location(command['location']):
            return False, f"Location '{command['location']}' not found"

    return True, "Command is valid"

def is_valid_location(self, location):
    """Check if the location is valid for navigation"""
    # Implementation would check against known locations
    valid_locations = ['kitchen', 'living room', 'bedroom', 'office', 'garage']
    return location.lower() in valid_locations
```

## Troubleshooting and Best Practices

### Common Issues and Solutions

1. **Poor Audio Quality**:
   - Use a high-quality microphone
   - Reduce background noise
   - Implement noise reduction algorithms
   - Test in controlled environments first

2. **Command Recognition Errors**:
   - Improve command parsing patterns
   - Use confidence scores to filter uncertain transcriptions
   - Implement command confirmation for critical actions
   - Provide feedback when commands are not understood

3. **Latency Issues**:
   - Optimize audio processing pipeline
   - Use smaller Whisper models for faster inference
   - Implement streaming audio processing
   - Consider edge computing for real-time processing

### Best Practices

1. **Always provide feedback** to the user about command recognition and execution status
2. **Implement safety checks** before executing robot actions
3. **Use configurable parameters** for different environments and use cases
4. **Log all commands** for debugging and analysis
5. **Test in various acoustic conditions** to ensure robustness
6. **Provide fallback mechanisms** when voice recognition fails
7. **Consider privacy implications** of voice data processing

### Performance Optimization

For real-time applications, consider these optimization techniques:

```python
# Use threading for non-blocking audio processing
import threading
from queue import Queue

class OptimizedVoiceProcessor:
    def __init__(self):
        self.audio_queue = Queue()
        self.result_queue = Queue()
        self.running = True

        # Start processing thread
        self.processing_thread = threading.Thread(target=self.process_audio_loop)
        self.processing_thread.start()

    def process_audio_loop(self):
        """Process audio in a separate thread for better performance"""
        while self.running:
            if not self.audio_queue.empty():
                audio_data = self.audio_queue.get()
                result = self.model.transcribe(audio_data)
                self.result_queue.put(result)
```

This implementation provides a complete voice-to-action system using OpenAI Whisper, demonstrating the conversion of voice commands into actionable ROS 2 tasks with proper pipeline setup and error handling.

## Summary

This chapter covered the fundamentals of voice-to-action systems using OpenAI Whisper. You learned how to:
- Set up and integrate Whisper for speech recognition
- Convert voice commands to ROS 2 tasks
- Create a complete pipeline for voice processing
- Implement best practices for robust voice command systems

[Next: Cognitive Planning with LLMs](./cognitive-planning.md) - Learn how to translate natural language into ROS 2 action sequences using large language models.