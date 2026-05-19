# ABB-Simulator-for-Controller-Application-and-HMI-Graphics-Testing
To design and implement a simulator that replicates the behaviour of a controller application and enables the functional testing of corresponding HMI graphics — all within a software-only environment that requires no physical hardware and communicates over a standardised industrial protocol.

This project runs on <<Python 3.13.13>>, on <<Ubuntu WSL2 for Windows 11>>.

Ensure that the below command is run on your system before running the code.

<<pip install pymodbus==3.6.8 streamlit plotly --break-system-packages>>

It installs the necessary dependencies for this project.

## Workflow / Flowchart

```mermaid
graph TD
    Start([Start: Production order received]) --> Step1

    Step1["1. Sensor input & environment scan<br/>Vision, proximity, torque, encoder sensors"] --> Step2
    Step2["2. PLC / main controller<br/>Interprets commands, monitors safety signals"] --> SafetyCheck

    SafetyCheck{"Safety check OK?<br/>E-stop, collision zone clear"}
    SafetyCheck -- No --> EStop["Emergency stop<br/>Alert operator, halt arm"]
    EStop -. Retry after fix .-> Step1
    SafetyCheck -- Yes --> Step3

    Step3["3. Motion planning (trajectory)<br/>Inverse kinematics, path optimisation"] --> Step4
    Step4["4. Joint actuator control (PID loop)<br/>Servo motors, encoders, torque feedback"] --> Step5
    Step5["5. Task execution<br/>Welding / Painting / Assembly"] --> Step6

    Step6["6. Real-time feedback loop<br/>Encoder, force, vision data -> PID adjust"] --> TaskCheck

    TaskCheck{"Task completed correctly?<br/>Sensor confirms position"}
    TaskCheck -- No --> Recalibrate["Recalibrate arm<br/>Adjust trajectory, retry"]
    Recalibrate --> Step3
    TaskCheck -- Yes --> Step7

    Step7["7. Quality inspection<br/>Camera vision, laser scan, weld check"] --> QualityCheck

    QualityCheck{"Quality check passed?<br/>Tolerances met"}
    QualityCheck -- No --> Reject["Reject / rework<br/>Flag, remove, alert"]
    QualityCheck -- Yes --> Step8

    Step8["8. Log data & update SCADA/MES<br/>Cycle time, errors, maintenance flags"] --> MoreParts

    MoreParts{"More parts to process?"}
    MoreParts -- Yes --> Step1
    MoreParts -- No --> End([End: Shift complete / standby])
```
