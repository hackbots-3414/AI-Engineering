# AI Engineering Notebook — [2027]-[DM]

<!-- How to use this notebook: see HOWTO-ai-engineering-notebook.md. Copy the entry below for each new challenge, and put the newest entry at the top. -->

---

# 2026-12-3 — Simple Shooter Build (Inspiration from 2025-Reefscape)

**Author(s): DM** · **Type:** New / Refinement of [link] · **Project:** Robot / Tool · **Prompt run by:** · **AI & model:** · **PR:** · **Status:** Drafting

## Challenge
<!-- What problem, why it matters, who uses the result -->


**Out of scope:**
Do not affect any other Subsystems.

## Prompt
<!-- ✂️ Copy from here to "End of Prompt". The AI sees only this part. -->

### Context
<!-- What the AI can't guess: repo, existing files, design assumptions -->




### Behavior
<!-- Steps, inputs → outputs, "when X, then Y", edge cases -->


### Acceptance Criteria
<!-- Observable checks: normal behavior, failure modes, what must be visible on the dashboard -->
 - 


### Constraints
<!-- Robot: WPILib / Phoenix 6 / best practices / IO layer / sim. Tool: platform, users, data, offline? -->


### Components
<!-- One line each: Role · Part · CAN ID / port · limits · notes -->

### Safety
<!-- Current/soft limits, behavior when disabled or a sensor fails; no secrets or personal info -->

 - Look for specefic battery Voltage, and make sure the Code is Power efficient so batter usage  is never below 7.
 - If Brownout Level Less than 7 then Log it.
 - If Motor becomes overwhelmed and starts to Heat up Log it.

### How I Want the AI to Work
<!-- Paste prompt-library/standard-ai-instructions.md here, plus any additions for this challenge -->

Here are the Best practices for our Team: https://therekrab.github.io/frc-programming-reference/.
Use Gradle to compile the code.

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






----------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------





# AI Engineering Notebook — [2027]-[DM]

<!-- How to use this notebook: see HOWTO-ai-engineering-notebook.md. Copy the entry below for each new challenge, and put the newest entry at the top. -->

---

# 2026-11-30 — Simple Shooter Build (Inspiration from 2026-Rebuilt)

**Author(s): DM** · **Type:** New / Refinement of [link] · **Project:** Robot / Tool · **Prompt run by:** · **AI & model:** · **PR:** · **Status:** Drafting

## Challenge
<!-- What problem, why it matters, who uses the result -->
Create code that is effective and suitable for for the shooter subsystem of the team 3414's robot from FRC 2026 comeption, and be able to do constant shooting. We( as in the drivers ) should be able to control the speed of the fuel as it is shooting out. We should be able to control the whole subsystem and its actions with Smartdashboard.

**Out of scope:**
Do not affect any other Subsystems.

## Prompt
<!-- ✂️ Copy from here to "End of Prompt". The AI sees only this part. -->

### Context
<!-- What the AI can't guess: repo, existing files, design assumptions -->
Put Code into this repo: https://github.com/hackbots-3414/2027_Preseason.

 - 2 Kraken x60 motors are in the shooter subsystem
 - Compatible with CTRE.
 - Start a new folder in the project and name it the name of the project +"AI Shooter "
 - Use the files in this subdirectory sa a reference for  the desired structure. This is past code that is verified to work, so try to rely on integrating similar functions for the new repo. Do not implement tracking, simple set the motors to move in order to shoot balls. Don't just copy and paste the code. https://github.com/hackbots-3414/2026_Rebuilt/tree/main/CompBot/src/main/java/frc/robot/subsystems/shooter


### Behavior
<!-- Steps, inputs → outputs, "when X, then Y", edge cases -->
 - Use PS5 Controller Mappings:
     - While R2 is Pressed, Execute the Shoot fuction which will shoot the fuel.
 - Have a variety of variables that control the shooter behavior - anything that may need to be tuned should not be a plain, labelless value.

### Acceptance Criteria
<!-- Observable checks: normal behavior, failure modes, what must be visible on the dashboard -->
Put Code into this branch on this repo: https://github.com/hackbots-3414/2027_Preseason/tree/Dheeraj-2.

 - Compatible with CTRE.
 - Make possible through WPILib VSCode 2026.
 - logging should be possible through Advantage Scope.
 - log both motors being used for the shooter.
 - We want some basic unit testing code that can be run in order to verify parts of the subsystem work. Also make sure the sim IO is properly set up for testing the subsystem in simulation.
 - Properly and clearly comment the code. Do not do so excessilvey, but make sure it can be easily understood. Try to avoid excessive multi-line comments unless it is neccesary.


### Constraints
<!-- Robot: WPILib / Phoenix 6 / best practices / IO layer / sim. Tool: platform, users, data, offline? -->
 - Create the entirety of the Shooter subsystem through an IO layer.
 - Use this as a refrence : https://github.com/hackbots-3414/2026_Rebuilt/tree/main/CompBot/src/main/java/frc/robot/subsystems/shooter DO NOT MODIFY ANYTHING IN IT, only use as a refrence
 - replace the existing shooter subsystem in this branch.
 - We should be able to control the speed of the fuel as it is shooting out, stored as a constant.
 - We should be able to control the whole subsystem and its actions with Smartdashboard. We should be able to access certain values on SmartDashboard, as well as modify values for tuning.

### Components
<!-- One line each: Role · Part · CAN ID / port · limits · notes -->
 - look at our shooter constants for reference: https://github.com/hackbots-3414/2026_Rebuilt/tree/main/CompBot/src/main/java/frc/robot/subsystems/shooter/ShooterConstants.java

### Safety
<!-- Current/soft limits, behavior when disabled or a sensor fails; no secrets or personal info -->

 - Look for specific battery Voltage, and make sure the Code is Power efficient so batter usage  is never below 7.
 - If Brownout Level Less than 7 then Log it.
 - If Motor becomes overwhelmed and starts to Heat up Log it.

### How I Want the AI to Work
<!-- Paste prompt-library/standard-ai-instructions.md here, plus any additions for this challenge -->

Here are the Best practices for our Team: https://therekrab.github.io/frc-programming-reference/.
Use Gradle to compile the code. If you cannot find out how to compile the code, ask the user for more instructions.

**— End of Prompt —**

## Validation Plan
<!-- Write before you see any code -->
- **How I'll test:** Use unit tests provided by claude, test in sim gui, make sure controller bindings work
- **My own checks (not given to the AI):** 
- **What the AI couldn't verify:** <!-- fill in after it responds -->
- **Comfort (1–5):** · **Would help me understand:** · **Explain-back with / date:** 

## Outcome
- **Prompt sent:** [chat link] · **Produced:** Shooter subsystem · **First try?** Yes **Follow-ups:** No **Time:** 14 minutes, 28 seconds
- **Pluses:** 
- **Deltas:** 
- **AI mistakes caught:** 
- **What I learned:** 
- **Prompt lessons:** 
Prompt improvements for next time:

Specify CAN IDs explicitly — The reference had IDs 53/54 for a different robot. Without your actual IDs, I had to guess (50/51). Add a Components entry like Shooter Motor 1 · TalonFX · CAN 20 · RIO bus.

State motor mounting orientation — "2 Kraken x60 motors" doesn't say if they face the same direction or oppose each other. This directly determines MotorAlignmentValue.Aligned vs Opposed. One wrong line breaks the shooter.

Clarify the reference's scope — The 2026 reference has a hood, tracking, and complex aiming. Saying "use it for structure, we only need the flywheel velocity part" would avoid ambiguity about how much to adapt vs. skip.

Clarify "folder name" for Java projects — "Name the folder 2027_Preseason AI Shooter" conflicts with Java package-naming rules (spaces, leading digits). Specify whether you want a documentation folder at the project root, or a Java package (which needs a valid identifier like shooter).

AdvantageScope logging depth — Your team references AdvantageScope, but AdvantageKit (the full structured logging framework) is different from plain SmartDashboard. If you want typed struct-logged signals in .wpilog, say "use AdvantageKit / AutoLog". If SmartDashboard + DataLogManager is sufficient, say that.

**Add an "Ask Me" clause** when there is missing context or something is uncertain.  The rules for this need to be defined for the task.  Sometimes they will be straight-forward and we can allow for more assumptions and sometimes we want very specific things to be asked.

## Mentor Review
- **Reviewer / date:** · **Comments:** 





----------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------






# AI Engineering Notebook — [2027]-[DM]

<!-- How to use this notebook: see HOWTO-ai-engineering-notebook.md. Copy the entry below for each new challenge, and put the newest entry at the top. -->

---

# 2026-11-30 — Simple Elevator Build (Inspiration from 2025-Reefscape)

**Author(s): SK** · **Type:** New / Refinement of [link] · **Project:** Robot / Tool · **Prompt run by:** · **AI & model:** · **PR:** · **Status:** Drafting

## Challenge
<!-- What problem, why it matters, who uses the result -->
The challenge is to create an Elevator where 3 buttons should be able to allow the robot to move to the 3 different elevations or 4 stage elevators to go to 4 levels. Level 1 being the shortest, and level 3 or Level 4 being the highest.

**Out of scope:**
Do not affect any other Subsystems.

## Prompt
<!-- ✂️ Copy from here to "End of Prompt". The AI sees only this part. -->

### Context
<!-- What the AI can't guess: repo, existing files, design assumptions -->
Put Code into this repo: https://github.com/hackbots-3414/2027_Preseason.

 - Compatible with CTRE.
 - 2 Kraken x60s for the Elevator.
 - From this file use these as constants for how far the elevator needs to go ONLY use L1,L2,L3,L4 heights: https://github.com/hackbots-3414/2025_Reefscape/blob/main/ThriftyTest/src/main/java/frc/robot/subsystems/elevator/ElevatorState.java.
 - Start a new folder in the project and name it the name of the project +"MADE BY AI( DJ )"


### Behavior
<!-- Steps, inputs → outputs, "when X, then Y", edge cases -->
 - Use PS5 Controller: 
 - When right upper bumper is pressed elevator inreases its height of 1
 - When left upper bumper is pressed elevator decrease its height of 1

### Acceptance Criteria
<!-- Observable checks: normal behavior, failure modes, what must be visible on the dashboard -->
 - We should be able to log both of the Motors being used for the elevator.
 - Logging should be possible through Advantage Scope.
 - Make possible through VSCODE 2026.
 - On simulation once the buttons are pressed let us know what Level the elevator has been raised to (Elastic/Glass).


### Constraints
<!-- Robot: WPILib / Phoenix 6 / best practices / IO layer / sim. Tool: platform, users, data, offline? -->
 - Create the entirety of the Elevator Subsystem through an IO Layer: Use this as a reference for structure and how to create it but DO NOT modify any of the files in here only use as a reference: https://github.com/hackbots-3414/2025_Reefscape/tree/main/ThriftyTest/src/main/java/frc/robot/subsystems/elevator.

### Components
<!-- One line each: Role · Part · CAN ID / port · limits · notes -->
 - Look at our Elevator Constants: https://github.com/hackbots-3414/2025_Reefscape/blob/main/ThriftyTest/src/main/java/frc/robot/subsystems/elevator/ElevatorConstants.java.

### Safety
<!-- Current/soft limits, behavior when disabled or a sensor fails; no secrets or personal info -->
 - Look for specefic battery Voltage, and make sure the Code is Power efficient so batter usage  is never below 7.
 - If Brownout Level Less than 7 then Log it.
 - If Motor becomes overwhelmed and starts to Heat up Log it.

### How I Want the AI to Work
<!-- Paste prompt-library/standard-ai-instructions.md here, plus any additions for this challenge -->

Here are the Best practices for our Team: https://therekrab.github.io/frc-programming-reference/.
Use Gradle to compile the code.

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






----------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------
----------------------------------------------------------------------------------------------------------------------------------






# 2026-11-23 — Create initial robot project 

**Author(s): DM** · **Type:** New · **Project:** Robot · **Prompt run by:** MrZ· **AI & model:** Opus 5.5 High· **PR:** · **Status:** Drafting

## Challenge
Write a basic control script that commands a robot to approach the edge of any road, pause to confirm the path is clear (not if it were up to me), drive straight across to the opposite curb, and come to a complete stop insted of freaking out and moving.
<!-- What problem, why it matters, who uses the result -->

**Out of scope:**
Don't affect, change or modify any other subsystems
## Prompt
<!-- ✂️ Copy from here to "End of Prompt". The AI sees only this part. -->

### Context
<!-- What the AI can't guess: repo, existing files, design assumptions -->
put code in here: https://github.com/hackbots-3414/2027_Preseason.git

 - Compatible with CTRE
 - Uses Kraken x60 in all 4 drive motors
 - Uses Kraken x45 in all 4 steer motors
 - Start a new folder in the project and name it the name of the project +"MADE BY AI( DJ )"


### Behavior
<!-- Steps, inputs → outputs, "when X, then Y", edge cases -->
In a PS5 controller:
 - Left joystick pushed forwards -> Forward
 - Left joystick pushed backwards -> Backwards
 - Left joystick pushed to the left -> Goes to the Left
 - Left joystick pushed to the right -> Goes to the Right

 - Right joystick pushed to the right -> Robot rotates clockwise
 - Right joystick pushed to the left -> Robot rotates counter clockwise

### Acceptance Criteria
<!-- Observable checks: normal behavior, failure modes, what must be visible on the dashboard -->

 - Compatible with CTRE
 - Uses Kraken x60 in all 4 drive motors
 - Uses Kraken x45 in all 4 steer motors
 - Should have logging mechanism compatibility with 2026 Advantage Kit
 - Use generated Tuner Constraints https://github.com/hackbots-3414/2027_Preseason/blob/main/src/main/java/frc/robot/generated/TunerConstants.java
 - Make it be able to Swerve Drive
 - Make it possible to go through VSCode 2026
 - be able to update the field, where we can view the robot be simulated on GLASS



### Constraints
<!-- Robot: WPILib / Phoenix 6 / best practices / IO layer / sim. Tool: platform, users, data, offline? -->

 - DO NOT MODIFY Generated Tuner Constraints: https://github.com/hackbots-3414/2027_Preseason/blob/main/src/main/java/frc/robot/generated/TunerConstants.java

 - Make it be able to Swerve Drive
 - Make it possible to go through VSCode 2026


### Components
<!-- One line each: Role · Part · CAN ID / port · limits · notes -->
- 

### Safety
<!-- Current/soft limits, behavior when disabled or a sensor fails; no secrets or personal info -->

 - Look for specific Battery Voltage, and make sure the Code is Power efficient thus giving better usage is never below 7
 - If Brownout level less than 7 log it

### How I Want the AI to Work
<!-- Paste prompt-library/standard-ai-instructions.md here, plus any additions for this challenge -->

 - Build based on specifications above
 - Run it on a simulation
 - If error occurs re-make and retest 
 - when it is good send it to me
 - I will deceide wether it needs any more adjustments and you repeat the whole process again

**— End of Prompt —**

## Validation Plan
<!-- Write before you see any code -->
- **How I'll test:** 
- **My own checks (not given to the AI):** 
- **What the AI couldn't verify:** <!-- fill in after it responds -->
- **Comfort (1–5):** · **Would help me understand:** · **Explain-back with / date:** 

## Outcome
- **Prompt sent:** [chat link] · **Produced:** [PR / files] · **First try?** · **Follow-ups:** · **Time:** ~350 seconds
- **Pluses:** 
- **Deltas:** 
- **AI mistakes caught:** 
- **What I learned:** 
- **Prompt lessons:** 

## Mentor Review
- **Reviewer / date:** · **Comments:** 































































































































































































































# AI Engineering Notebook — [2027]-[DM]

<!-- How to use this notebook: see HOWTO-ai-engineering-notebook.md. Copy the entry below for each new challenge, and put the newest entry at the top. -->

---

# 2026-12-3 — Simple Shooter Build (Inspiration from 2025-Reefscape)

**Author(s): DM** · **Type:** New / Refinement of [link] · **Project:** Robot / Tool · **Prompt run by:** · **AI & model:** · **PR:** · **Status:** Drafting

## Challenge
<!-- What problem, why it matters, who uses the result -->


**Out of scope:**
Do not affect any other Subsystems.

## Prompt
<!-- ✂️ Copy from here to "End of Prompt". The AI sees only this part. -->

### Context
<!-- What the AI can't guess: repo, existing files, design assumptions -->




### Behavior
<!-- Steps, inputs → outputs, "when X, then Y", edge cases -->


### Acceptance Criteria
<!-- Observable checks: normal behavior, failure modes, what must be visible on the dashboard -->
 - 


### Constraints
<!-- Robot: WPILib / Phoenix 6 / best practices / IO layer / sim. Tool: platform, users, data, offline? -->


### Components
<!-- One line each: Role · Part · CAN ID / port · limits · notes -->

### Safety
<!-- Current/soft limits, behavior when disabled or a sensor fails; no secrets or personal info -->

 - Look for specefic battery Voltage, and make sure the Code is Power efficient so batter usage  is never below 7.
 - If Brownout Level Less than 7 then Log it.
 - If Motor becomes overwhelmed and starts to Heat up Log it.

### How I Want the AI to Work
<!-- Paste prompt-library/standard-ai-instructions.md here, plus any additions for this challenge -->

Here are the Best practices for our Team: https://therekrab.github.io/frc-programming-reference/.
Use Gradle to compile the code.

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
