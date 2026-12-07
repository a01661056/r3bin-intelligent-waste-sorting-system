# R3Bin — Intelligent Waste Sorting System

A physical waste-sorting prototype that combines ATmega16 control, local image classification on a Raspberry Pi 5, and a motorized six-compartment sorter.

<p align="center">
  <img src="assets/complete-physical-prototype-three-quarter.png" width="420" alt="Three-quarter view of the assembled R3Bin prototype showing the inlet, control panel, and collection bucket">
</p>

[Watch on YouTube](https://youtu.be/eC5EfTwEhFM) · [Final Project Presentation (Spanish)](media/R3Bin_Final_Presentation.pdf)

## Project Overview

R3Bin classifies one object at a time. An ultrasonic hand trigger starts the selected operating mode. The ATmega16 opens the inlet, moves the item into an enclosed camera booth, and requests a classification from the Raspberry Pi. The controller positions the rotary disk and releases the item into the corresponding compartment. Sorting, statistics, and an educational game share the same hardware.

## Project Highlights

| Capability | Demonstrated result |
| --- | --- |
| Local vision and sorting | Six output categories, plus a separate no-object response |
| Classification trial | 40 correct of 50 trials across five tested categories (80%) |
| Sorting cycle | 13.56 s average in the project presentation |
| Storage | 15 L total, partitioned into six compartments |

## My Contributions

- Designed the mechanical assembly and 3D models, including the enclosure and sorting mechanisms.
- Co-developed the ATmega16 firmware and Raspberry Pi software for camera capture and local inference.
- Designed and integrated the UART protocol that coordinates capture requests and classification results between the ATmega16 and Raspberry Pi.
- Designed the servo sequencing and homing-switch logic for indexing the sorting disk, calibrated actuator motion, and integrated the electronics, firmware, and mechanics.

## System Architecture

| Subsystem | Responsibility |
| --- | --- |
| ATmega16 controller | Sequences the capture and sorting cycle, polls inputs, drives local feedback, and updates EEPROM |
| Raspberry Pi 5 | Captures a camera frame, preprocesses it, runs the model, and replies with a normalized label |
| Sorting mechanism | Servo lid and booth gates, stepper-indexed sorting disk, and removable compartmented bucket |
| User interface | Potentiometer, buttons, ultrasonic sensor, 16×2 LCD, indicator LEDs, and buzzer |

<table>
  <tr><th>Mechanical layout</th><th>Internal mechanism</th></tr>
  <tr>
    <td width="50%"><img src="assets/cad-vs-irl.jpg" alt="ForgeCAD model beside the assembled R3Bin prototype"></td>
    <td width="50%"><img src="assets/internal-mechanism.jpg" alt="Actuators and sorting path through the rear acrylic panel"></td>
  </tr>
</table>

![Original control diagram showing ATmega16, Raspberry Pi, sensors, and actuators](assets/control-architecture.png)

## Technology Stack

| Area | Technologies |
| --- | --- |
| Embedded control | ATmega16, register-level C, AVR-GCC, ADC, GPIO, EEPROM |
| Computer vision | Raspberry Pi 5, Logitech C270, Python, OpenCV, NumPy |
| Model inference | TensorFlow Lite / LiteRT, Teachable Machine model export |
| Interfaces | 9600-baud UART, 100 kHz I²C/TWI, step/direction GPIO |
| Actuation | PCA9685, MG996R servos, NEMA 17 stepper, DRV8825, KW11 homing switch |
| Mechanical design | ForgeCAD, 3D printing, laser-cut PVC and acrylic |

## Technical Implementation

### Firmware, interaction, and motion

The C firmware runs a polling-based control loop. The ADC reads the mode selector, and the ultrasonic trigger commits the selected mode. Filtering Mode sorts and counts items. Stats Mode displays or resets the stored counts. Game Mode prompts for a category and updates the score and EEPROM high score. The stepper homes against the KW11 switch before moving to calibrated sector positions. The PCA9685 generates servo PWM for the inlet and photo-booth gates.

<table>
  <tr><th>Operator controls</th><th>Sorting sequence</th></tr>
  <tr>
    <td width="43%"><img src="assets/user-interface.jpg" alt="Control panel with LCD, mode selector, indicators, and ultrasonic sensor"></td>
    <td width="57%"><img src="assets/waste-sorting-process.jpg" alt="Object insertion, camera booth, disk indexing, and collection sequence"></td>
  </tr>
</table>

### Camera capture and classification

The controller sends a newline-terminated `CAPTURE` request. The Pi opens the camera, samples frames, converts the retained frame from BGR to RGB, and resizes it to the model input shape. Float inputs are normalized to −1 to +1. The highest-scoring output maps to `METAL`, `ORGANIC`, `PAPER`, `PLASTIC`, `BATTERIES`, `OTHER`, or `NO_OBJECT`. The checked-in script maps scores below 0.60 to `OTHER`, except for `NO_OBJECT`. A missing frame also produces `NO_OBJECT`.

The UART link separates Linux camera and inference latency from low-level motion control. The hardware notes document the common ground and the voltage divider on the ATmega16 transmit line.

## Build and Run

Build the checked-in embedded firmware with AVR-GCC and AVR Binutils, then use an AVR programmer only when the target hardware is connected.

```sh
make -C firmware compile FILE=atmega16.c
```

On the Raspberry Pi, enable the hardware UART and make `/dev/serial0` available to the process. Use a virtual environment with the Pi dependencies installed and place the model and labels where the script expects them.

```sh
python -m pip install -r raspberry/requirements.txt
mkdir -p "$HOME/r3bin/model"
cp raspberry/model_unquant.tflite raspberry/labels.txt "$HOME/r3bin/model/"
python raspberry/r3bin_uart_camera_capture.py
```

See the [firmware instructions](firmware/README.md), [vision service notes](raspberry/README.md), and [hardware summary](docs/hardware-summary.md) for setup and wiring.

## Experimental Validation

| Category | Correct / Tested |
| --- | ---: |
| Plastic | 10 / 10 |
| Paper/cardboard | 8 / 10 |
| Metal | 8 / 10 |
| Organic | 8 / 10 |
| Batteries | 6 / 10 |

The presentation reports a mean classification time of **2.18 s** and a mean full sorting cycle of **13.56 s**. The 80% result describes these 50 trials. No separate result is reported for the fallback category. The ATmega16 build and Python syntax were verified for this repository revision. Camera inference and motion were demonstrated on the original prototype. [Timing, dimensions, and power measurements](docs/validation-results.md)

## Engineering Challenges and Trade-offs

- An enclosed photo booth improved lighting control and constrained pose variation. Settling and frame capture contribute to cycle time.
- Homing establishes a repeatable angular reference. The prototype still relies on calibrated sector offsets, linkage tolerances, and controlled release.
- The team used hand-cut styrene for the final dividers. The print kits preserve earlier mechanical iterations.

## Limitations and Future Work

The tested prototype handles one item at a time. The reported object envelope was 8 × 8 × 8 cm and 5–300 g. More diverse held-out objects and lighting conditions would help quantify classifier generalization.

## Repository Guide

| Directory | Contents |
| --- | --- |
| [assets](assets/) | Project photos and mechanical comparison |
| [firmware](firmware/) | ATmega16 C source and Makefile |
| [raspberry](raspberry/) | Vision service, model, labels, and dependencies |
| [forgecad](forgecad/), [print-kits](print-kits/), [manufacturing](manufacturing/) | Parametric models, printable parts, and fabrication references |
| [docs](docs/), [media](media/) | Technical notes, validation, and final presentation |

## Team and Attribution

- **Ricardo Morán Ávila** — Mechanical design and 3D modeling, UART protocol design and integration, servo sequencing, sorting-disk homing logic, system integration, and co-development of the ATmega16 and Raspberry Pi software.
- **Joaquín Ruenes Hernández** — Electronics soldering and co-development of the ATmega16 and Raspberry Pi software.
- **Rafael Tello Arenas** — Trained the classification model and coordinated camera setup and image collection for the dataset.

The team integrated and demonstrated the full system.
