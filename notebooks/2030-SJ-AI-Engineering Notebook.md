
# YYYY-MM-DD — Challenge Short Name

**Author(s):** · **Type:** New / Refinement of [link] · **Project:** Robot / Tool · **Prompt run by:** · **AI & model:** · **PR:** · **Status:** Drafting

## Challenge
<!-- What problem, why it matters, who uses the result -->

**Out of scope:**

## Prompt
<!-- ✂️ Copy from here to "End of Prompt". The AI sees only this part. -->

### Context
<!-- What the AI can't guess: repo, existing files, design assumptions -->

### Behavior
<!-- Steps, inputs → outputs, "when X, then Y", edge cases -->

### Acceptance Criteria
<!-- Observable checks: normal behavior, failure modes, what must be visible on the dashboard -->
- [ ] 

### Constraints
<!-- Robot: WPILib / Phoenix 6 / best practices / IO layer / sim. Tool: platform, users, data, offline? -->

### Components
<!-- One line each: Role · Part · CAN ID / port · limits · notes -->
- 

### Safety
<!-- Current/soft limits, behavior when disabled or a sensor fails; no secrets or personal info -->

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



# 2026-11-30 — Simple Elevator Build (Inspiration from 2025-Reefscape)

**Author(s): SK** · **Type:** New / Refinement of [link] · **Project:** Robot · **Prompt run by:** Mr. Z · **AI & model:** · **PR:** · **Status:** Drafting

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
Please replace the existing elevator subsystem on this branch.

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


# 2026-11-23 — Create Initial Robot Project

**Author(s):** · **Type:** New · **Project:** Robot · **Prompt run by:** · **AI & model:** · **PR:** · **Status:** Drafting

## Challenge
Creating a program that allows the robot to move around. It will be used for Drivetrin, which will help the robot to move
<!-- What problem, why it matters, who uses the result -->

**Out of scope:**
Don't modify, change, or alter any other subsystems

## Prompt
<!-- ✂️ Copy from here to "End of Prompt". The AI sees only this part. -->

### Context
<!-- What the AI can't guess: repo, existing files, design assumptions -->
Put code in here: https://github.com/hackbots-3414/2027_Preseason.git

- Compatible with CTRE
- Integrates Kraken X60 for all 4 Drive Motors
- Integrates Kraken X45 for all 4 Steer Motors
- Should have the ability to have Logging Mechanism with 2026 Advantage Kit
- Use Generated Tuner Constants: 


### Behavior
<!-- Steps, inputs → outputs, "when X, then Y", edge cases -->

In a PS5 controller, the following are the movement mappings:
   
- Left Joystick Pushed Up -> Forward
- Left Joystick Pushed Down -> Backwards
- Left Joystick Pushed Left -> Goes to the left
- Left Joystick Pushed Right -> Goes to the right

- Right Joystick Pushed Right -> Robot Rotates Clockwise
- Right Joystick Pushed Left -> Robot Rotates Anti-Clockwise

### Acceptance Criteria
<!-- Observable checks: normal behavior, failure modes, what must be visible on the dashboard -->
- Should have the ability to have Logging Mechanism with 2026 Advantage Kit

- Make possible for Swerve Drive
- Make possible through VSCODE 2026

- [ ] 

### Constraints
<!-- Robot: WPILib / Phoenix 6 / best practices / IO layer / sim. Tool: platform, users, data, offline? -->

### Components
<!-- One line each: Role · Part · CAN ID / port · limits · notes -->
- 

### Safety
<!-- Current/soft limits, behavior when disabled or a sensor fails; no secrets or personal info -->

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