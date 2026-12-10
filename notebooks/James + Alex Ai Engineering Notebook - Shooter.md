# AI Engineering Notebook — [2029]-[AFE, JMP]

<!-- How to use this notebook: see HOWTO-ai-engineering-notebook.md. Copy the entry below for each new challenge, and put the newest entry at the top. -->

---

# 2026-12-03 — Challenge Short Name

**Author(s):** James Micah Potter, Alexander Fitzpatrick Erickson · **Type:** New Shooter Code · **Project:** Robot · **Prompt run by:** · **AI & model:** · **PR:** · **Status:** Drafting

## Challenge
<!-- What problem, why it matters, who uses the result -->
To build a shooter subsystem that fires fuel.

**Out of scope:** 
Do not focus on other subsystems.
Only work on the shooting ability for the robot.

## Prompt
<!-- ✂️ Copy from here to "End of Prompt". The AI sees only this part. -->

### Context
<!-- What the AI can't guess: repo, existing files, design assumptions -->
Put the code in the repository: https://github.com/hackbots-3414/2027_preseason
Use the README.md file in https://github.com/hackbots-3414/2026_Rebuilt to find the motor ids for the shooter
The type of motor for the shooter motors are the Kraken X60 by Cross The Road Electrionics
Use WPILib Java Libraries
Make compatible with 2026 VS Code
Use Gradle for simulating the robot code
Make code compatible with 2026 FRC Drivers Station (https://docs.wpilib.org/en/stable/docs/software/driverstation/driver-station.html) and 2026 Elastic (https://docs.wpilib.org/en/stable/docs/software/dashboards/elastic.html)

### Behavior
<!-- Steps, inputs → outputs, "when X, then Y", edge cases -->
Use a Playstation controller in controller slot 2.
On the controller, use L2 to start shooting, and L1 to stop shooting.
To shoot, apply a voltage to both shoot motors at the same time.
In SmartDashboard, give us an adjustable variable to manually adjust the shooter velocity.

### Acceptance Criteria
<!-- Observable checks: normal behavior, failure modes, what must be visible on the dashboard -->
- We should be able to log the shooter target velocity, the actual shooter velocity, and the voltages for both of the shooting motors. The logging should be possible through Advantage Scope.
- Make possible through VSCODE 2026.
- On Simulation through Gradle let us know what the shooting motors are doing (Shooting or not shooting, use Elastic/Glass)

### Constraints
<!-- Robot: WPILib / Phoenix 6 / best practices / IO layer / sim. Tool: platform, users, data, offline? -->
- When robot is on, enabled, and actively shooting, the robot should be shooting.
- When the robot is off, disabled, or disconnected, do not shoot at all.
- Create the entirety of the Shooter Subsystem through an IO Layer: Use this as a reference for structure and how to create it but DO NOT modify any of the files in here and only use it as a reference: https://github.com/hackbots-3414/2026_Rebuilt/tree/main/CompBot/src/main/java/frc/robot/subsystems/shooter

### Components
<!-- One line each: Role · Part · CAN ID / port · limits · notes -->
- Look at our shooter constants: https://github.com/hackbots-3414/2026_Rebuilt/blob/main/CompBot/src/main/java/frc/robot/subsystems/shooter/ShooterConstants.java
- Look at our generated tuner constants: https://github.com/hackbots-3414/2027_Preseason/blob/main/src/main/java/frc/robot/generated/TunerConstants.java

### Safety
<!-- Current/soft limits, behavior when disabled or a sensor fails; no secrets or personal info -->
Look for specefic battery Voltage, and make sure the code is Power efficient so battery usage is never below 7
If Brownout Level Less than 7 then Log it
If Motor becomes overwhelmed and starts to Heat up Log it

### How I Want the AI to Work
<!-- Paste prompt-library/standard-ai-instructions.md here, plus any additions for this challenge -->
Here are the best practices for our Team: https://therekrab.github.io/frc-programming-reference/

**— End of Prompt —**

## Validation Plan
<!-- Write before you see any code -->
- **How I'll test:** We will test in a simulated environment and judge how it works.
- **My own checks (not given to the AI):** Verify basic shooting functionality, verify smartdashboard connection and compatibility, verify proper logging.
- **What the AI couldn't verify:** <!-- fill in after it responds -->
- **Comfort (1–5):** · **Would help me understand:** · **Explain-back with / date:** 

## Outcome
- **Prompt sent:** [chat link] · **Produced:** [PR / files] · **First try?** · **Follow-ups:** · **Time:** 
- **Pluses:** 
- **Deltas:** 
- **AI mistakes caught:** 
- **What I learned:** 
- **Prompt lessons:** 

## Mentor Review
- **Reviewer / date:** · **Comments:** 
