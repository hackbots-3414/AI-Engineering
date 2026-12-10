# AI Engineering Notebook — [2027]-[CB]

<!-- How to use this notebook: see HOWTO-ai-engineering-notebook.md. Copy the entry below for each new challenge, and put the newest entry at the top. -->

---

# YYYY-MM-DD — Challenge Short Name

**Author(s):** · **Type:** New / Refinement of [link] · **Project:** Robot / Tool · **Prompt run by:** · **AI & model:** · **PR:** · **Status:** Drafting

## Challenge
To build a shooter subsystem that fires fuel.

**Out of scope:**
Do not focus on other subsystems, only work on the shooting ability for the robot.

## Prompt
<!-- ✂️ Copy from here to "End of Prompt". The AI sees only this part. -->

### Context
Put the code in the repository: https://github.com/hackbots-3414/2027_preseason
Use the README.md file in https://github.com/hackbots-3414/2027_Rebuilt to find the motor ids for the shooter
The type of motor for the shooter motors are the Kraken X60 by Cross the Road Electronics
Use WPILib Java Libraries
Make compatible with 2026 VS Code
Use Gradle for stimulating the robot code.
Make code compatible with FRC Drivers Station and 2026 Elastic

### Behavior
<!-- Steps, inputs → outputs, "when X, then Y", edge cases -->
Use a Playstation controller in controller spot 2
On the controller, use L2 to start shooting and L1 to stop shooting
In SmartDashboard, allow the value of a number to be read and adjust the shooter speed from there.

### Acceptance Criteria
<!-- Observable checks: normal behavior, failure modes, what must be visible on the dashboard -->
- We should be able to log the shooter target velocity, the actual shooter velocity, and the voltages for both of the shooting motors. The logging should be possible through Advantage Scope.
- On Simulation through Gradle let us know what the shooting motors are doing (shooting or not shooting, use Elastic/Glass). 

### Constraints
- When robot is on, enabled, and actively shooting, the robot should be shooting.
- When the robot is off, disabled, or disconnected, do not shoot at all.
- Create the entirety of the Elevator Subsystem through an IO Layer: Use this as a reference for structure and how to create it but DO NOT modify any of the files in here only use as a reference: https://github.com/hackbots-3414/2026_Rebuilt/tree/main/CompBot/src/main/java/frc/robot/subsystems/shooter


### Components
<!-- One line each: Role · Part · CAN ID / port · limits · notes -->
- Look at our shooter constants: https://github.com/hackbots-3414/2026_Rebuilt/blob/main/CompBot/src/main/java/frc/robot/subsystems/shooter/ShootConstants.java
- Look at our generated tuner constants: https://github.com/hackbots-3414/2027_Preseason/blob/main/src/main/java/frc/robot/generated/TunerConstants.java


### Safety
<!-- Current/soft limits, behavior when disabled or a sensor fails; no secrets or personal info -->
Look for specific battery Voltage, and make sure the code is Power efficient so battery usage is never below
If Brownout Level Less Than 7 then Log it
If Motor becomes overwhelmed and starts to Heat up Log it

### How I Want the AI to Work
<!-- Paste prompt-library/standard-ai-instructions.md here, plus any additions for this challenge -->
Here are the best practices for our Team: https://therekrab.github.io/frc-programming-reference/


**— End of Prompt —**

## Validation Plan
<!-- Write before you see any code -->
- **How I'll test:** We will test in a simulated environment and judge how it works.
- **My own checks (not given to the AI):** Verify basic shooting functionality, verify smartdashboard connection and compatibility. Verify that logging happens properly. 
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


# 2026-11-30 — Simple Elevator Build (Inspiration from 2025-Reefscape)

**Author(s): SK** · **Type:** New / Refinement of [link] · **Project:** Robot / Tool · **Prompt run by:** · **AI & model:** · **PR:** · **Status:** Drafting

## Challenge
<!-- What problem, why it matters, who uses the result -->

The challenge is that we want to create an Elevator where there should be 3 buttons which allow or 4 stage elevators to go to 4 levels. Level 1 being the shortest, and Level 4 being the highest. This is going to help the robot reach the correct scoring locations. 

**Out of scope:**
Do Not Affect the other Subsystems 

## Prompt
<!-- ✂️ Copy from here to "End of Prompt". The AI sees only this part. -->

### Context
<!-- What the AI can't guess: repo, existing files, design assumptions -->
Put Code into this repo: https://github.com/hackbots-3414/2027_Preseason

- Compatible with CTRE 
- 2 Kraken x60 For the Elevator
- From this file use these as Constants for how far the Elevator needs to go ONLY use L1,L2,L3,L4 Heights: https://github.com/hackbots-3414/2025_Reefscape/blob/main/ThriftyTest/src/main/java/frc/robot/subsystems/elevator/ElevatorState.java


### Behavior
<!-- Steps, inputs → outputs, "when X, then Y", edge cases -->
- Use PS5 Controller: 
  - When Triangle is Pressed Elevator Goes to the height of L4
  - When Square is Pressed Elevator goes to te Height of L3
  - When Circle is Pressed Elevator Goes to a Height of l2
  - When X is pressed Elevator Goes to a Height of L1

### Acceptance Criteria
<!-- Observable checks: normal behavior, failure modes, what must be visible on the dashboard -->
- We should be able to log both of the Motors being used for the Elevator 
  - Logging should be possible through Advantage Scope
- Make Possible through VSCODE 2026
- On Simulation once the buttons are pressed let us know what Level the elevator has been raised to (Elastic/Glass)


### Constraints
<!-- Robot: WPILib / Phoenix 6 / best practices / IO layer / sim. Tool: platform, users, data, offline? -->
- Create the entirety of the Elevator Subsystem through an IO Layer: Use this as a reference for structure and how to create it but DO NOT modify any of the files in here only use as a reference: https://github.com/hackbots-3414/2025_Reefscape/tree/main/ThriftyTest/src/main/java/frc/robot/subsystems/elevator

### Components
<!-- One line each: Role · Part · CAN ID / port · limits · notes -->
- Look at our Elevator Constants: https://github.com/hackbots-3414/2025_Reefscape/blob/main/ThriftyTest/src/main/java/frc/robot/subsystems/elevator/ElevatorConstants.java

### Safety
<!-- Current/soft limits, behavior when disabled or a sensor fails; no secrets or personal info -->
- Look for specefic battery Voltage, and make sure the Code is Power efficient so batter usage  is never below 7
- If Brownout Level Less than 7 then Log it 
- If Motor becomes overwhelmed and starts to Heat up Log it

### How I Want the AI to Work
<!-- Paste prompt-library/standard-ai-instructions.md here, plus any additions for this challenge -->

Here are the Best practices for our Team: https://therekrab.github.io/frc-programming-reference/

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





# 2026-11-23 — Create initial robot project

**Author(s): SK** · **Type:** New · **Project:** Robot · **Prompt run by:** MrZ· **AI & model:** Opus 5.5 High· **PR:** · **Status:** Drafting

## Challenge
Drivetrain: We are going to be making a program which will allow the robot to Drive around. This program will be for the Drivetrain, which will help the Robot drive around.

<!-- What problem, why it matters, who uses the result -->

**Out of scope:**
Don't effect other subsystems

## Prompt
<!-- ✂️ Copy from here to "End of Prompt". The AI sees only this part. -->

### Context
<!-- What the AI can't guess: repo, existing files, design assumptions -->

Put code in here: https://github.com/hackbots-3414/2027_Preseason.git

- Compatible with CTRE
- Uses Kraken X60 for all 4 Drive motors
- Uses Kraken X45 for all 4 Steer Motors
- Use Generated Tuner Constants: https://github.com/hackbots-3414/2027_Preseason/blob/Sai_Max/src/main/java/frc/robot/generated/TunerConstants.java


### Behavior
<!-- Steps, inputs → outputs, "when X, then Y", edge cases -->

In a PS5 controller:
  - Left Joystick Up -> Forward
  - Left Joystick Down -> Backwards
  - Left Joystick Left -> Goes to the Left
  - Left Joystick Right -> Goes to the Right

  - Right Joystick Right -> Robot Rotates Clockwise
  - Right Joystick Left -> Robot Rotates Anti Clockwise


### Acceptance Criteria
<!-- Observable checks: normal behavior, failure modes, what must be visible on the dashboard -->
- Should be able to have Logging mechanism compatibly with 2026 Advatage Kit
- Make possible for Swerve Drive 
- Make Possible through VSCODE 2026
- Have Uptodate Field, where We can see the Robot be Simulated on GLASS
- 

### Constraints
<!-- Robot: WPILib / Phoenix 6 / best practices / IO layer / sim. Tool: platform, users, data, offline? -->
- DO NOT modify generated Tuner Constants:  https://github.com/hackbots-3414/2027_Preseason/blob/Sai_Max/src/main/java/frc/robot/generated/TunerConstants.java

### Components
<!-- One line each: Role · Part · CAN ID / port · limits · notes -->
- Look At Generated Tuner Constants:  https://github.com/hackbots-3414/2027_Preseason/blob/Sai_Max/src/main/java/frc/robot/generated/TunerConstants.java


### Safety
<!-- Current/soft limits, behavior when disabled or a sensor fails; no secrets or personal info -->
- Look for specefic battery Voltage, and make sure the Code is Power efficient so batter usage  is never below 7
- If Brownout Level Less than 7 then Log it 

### How I Want the AI to Work
<!-- Paste prompt-library/standard-ai-instructions.md here, plus any additions for this challenge -->
Here are the Best practices for our Team: https://therekrab.github.io/frc-programming-reference/

**— End of Prompt —**

## Validation Plan
<!-- Write before you see any code -->
- **How I'll test:** 
- **My own checks (not given to the AI):** 
- **What the AI couldn't verify:** <!-- fill in after it responds -->
- **Comfort (1–5):** · **Would help me understand:** · **Explain-back with / date:** 

## Outcome
- **Prompt sent:** [chat link] · **Produced:** [PR / files] · **First try?** · **Follow-ups:** · **Time:** 48 seconds
- **Pluses:**
  - Converted all Xbox Bindings to PS5 bindings
  - Didn't affect the rest of the Program
  - Elevator Subsystem was not effected 
- **Deltas:** 
  - Didn't Create any folders for the changes, and changed it in the document
  - No Version control there
- **AI mistakes caught:**
  - N/A
- **What I learned:** 
  - Learned that you have to be very specific, and make sure that the instructions aredetailed as possible
- **Prompt lessons:** 
  - - Learned that you have to be very specific, and make sure that the instructions aredetailed as possible

## Mentor Review
- **Reviewer / date:** · **Comments:** 
