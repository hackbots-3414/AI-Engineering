# YYYY-MM-DD — Challenge Short Name

**Author(s):** · **Type:** New / Refinement of [link] · **Project:** Robot / Tool · **Prompt run by:** · **AI & model:** · **PR:** · **Status:** Drafting

## Challenge
<!-- What problem, why it matters, who uses the result -->
To build a shooter subsystem that fires feul.
**Out of scope:**
Do not focus on other subsystems.
Only work on the shooting ability for the robot.

## Prompt
<!-- ✂️ Copy from here to "End of Prompt". The AI sees only this part. -->


### Context
<!-- What the AI can't guess: repo, existing files, design assumptions -->
Put the code in the repository: https://github.com/hackbots-3414/2027_preseason
Use the README.md file in https://github.com/hackbots-3414/2026_Rebuilt to find the motor ids for the Shooter
The type of motor for the shooter motors are the Kraken x60 by Cross The Road Electronics 
Use WPILib Java Libraries
Make compatible with 2026 VS Code
Use Gradle for simulating the robot code
Make code compatable with 2026 FRC Drivers Station and 2026 

### Behavior
<!-- Steps, inputs → outputs, "when X, then Y", edge cases -->
Use a playstation controller in Slot 2 on the FRC drivers station
On the controller, use L2 to start shooting, and L1 to stop shooting.
To shoot, apply a voltage to both shoot motors at the same time. 
Check the voltage of the battery from the provided libraries.
In SmartDashboard, allow the value of a number to be read and adjust the shooter from there.

### Acceptance Criteria
<!-- Observable checks: normal behavior, failure modes, what must be visible on the dashboard -->
- We shoudld be able to log the shooter target velocity, the atual shooter velocity, and the voltages for both of the shooting motors. The logging should be possible through Advantage Scope. 
- Make possible through VSCODE 2026.
- On Simulation through Gradle let us know what the shooting motors are doing (Shooting or not shooting, use Elastic/Glass) 

### Constraints
<!-- Robot: WPILib / Phoenix 6 / best practices / IO layer / sim. Tool: platform, users, data, offline? -->
- When robot is on, enabled, and activley shooting, the motors should be shooting.
- When robot is off, disabed, or disconnected, do not shoot at all. 
- Ceate the entirety of the Shooter Subsystem through an IO Layer: Use this as a refrence for structure and how to create it but DO NOT modify any of the of the files in here only use a refrence: https:

### Components
<!-- One line each: Role · Part · CAN ID / port · limits · notes -->
- Look at our shooter constants: https://github.com/hackbots-3414/2026_Rebuilt/blob/main/CompBot/src/main/java/frc/robot/generate/TunerConstants.java
- Look At Generated Tuner Contants: https://github.com/hackbots-3414/2027_Preseason/blob/main/src/main/java/frc/robot/generated/TunerConstants.java

### Safety
<!-- Current/soft limits, behavior when disabled or a sensor fails; no secrets or personal info -->
Look for specific atter voltage, and make sure the code is Power efficient so batter usage is never below 7
If brownout Level less than 7 then log it
If motor becomes ovrwhelmed and starts to Heat up Log it

### How I Want the AI to Work
<!-- Paste prompt-library/standard-ai-instructions.md here, plus any additions for this challenge -->
Here are the best practices for our Team: https://therekrab.github.io/frc-programming-refrence/

**— End of Prompt —**

## Validation Plan
<!-- Write before you see any code -->
- **How I'll test:** We will test in a simulated enviornment and judge how it works.
- **My own checks (not given to the AI):** Verify basic shooting functionality, verify smartdashboard connection and compatability, Verify proper logging.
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





# 2026-11-23 — Create intiial robot project

**Author(s): SH** · **Type:** New · **Project:** Robot · **Prompt run by:** · **AI & model:** · **PR:** · **Status:** Drafting

## Challenge
Drivetrain: log in notebook verify code in integrity/functionality, using CTRE Kraken Motor, advantage kit, and Tuner Constants.
<!-- What problem, why it matters, who uses the result -->

**Out of scope:**
Don't effect other subsystems

## Prompt
<!-- ✂️ Copy from here to "End of Prompt". The AI sees only this part. -->

### Context
<!-- What the AI can't guess: repo, existing files, design assumptions -->
Put code in here: https://github.com/hackbots-3414/2027_Preseason.git

- Compaible with CTRE
- Uses Kraken x60 for all 4 Drive motors
- Uses Kraken x45 for all 4 Steer Motors
-Use generated Tuner Contraints: https://github.com/hackbots-3414/2027_Preseason/blob/main/src/main/java/frc/robot/generated/TunerConstants.java

### Behavior
<!-- Steps, inputs → outputs, "when X, then Y", edge cases -->

In a PS5 controller:
 - Left Joystick Up -> Forward
 - Left Joystick Down -> Bakcwards
 - Left Joystick Left -> Goes to the Left
 - Left Joystick right -> Goes to the Right

 - Right Joystick Right -> Robot Rotates Clockwise
 - Right Joystick Left -> Robot Robot rotates Anti Clockwise


### Acceptance Criteria
<!-- Observable checks: normal behavior, failure modes, what must be visible on the dashboard -->
- Should be able to have Logging mechanism compatibily with 2026 Advantage Kit
- Make possible for Swerve Drive
- Make Possible through VSCODE 2026
- Have uptodate Field, where We can see the Robot be Simualtd on GLASS
-


### Constraints
<!-- Robot: WPILib / Phoenix 6 / best practices / IO layer / sim. Tool: platform, users, data, offline? -->
- DO NOT modify generated Tuner Contraints: https://github.com/hackbots-3414/2027_Preseason/blob/main/src/main/java/frc/robot/generated/TunerConstants.java

### Components
<!-- One line each: Role · Part · CAN ID / port · limits · notes -->


### Safety
<!-- Current/soft limits, behavior when disabled or a sensor fails; no secrets or personal info -->
- Look from specific batter Voltage, and make sure the Code is Power efficient so battre usage is never below 7
- Brownout Level Less than 7 then Log it

### How I Want the AI to Work
<!-- Paste prompt-library/standard-ai-instructions.md here, plus any additions for this challenge -->



**— End of Prompt —**

## Validation Plan
<!-- Write before you see any code -->
- **How I'll test:** 
- **My own checks (not given to the AI):** 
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
