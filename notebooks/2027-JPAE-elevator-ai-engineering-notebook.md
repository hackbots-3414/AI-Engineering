# AI Engineering Notebook — [2027]-[JAMFPE]

<!-- How to use this notebook: see HOWTO-ai-engineering-notebook.md. Copy the entry below for each new challenge, and put the newest entry at the top. -->

---

# 2026-11-30 — Simple Elevator Build (Inspiration from 2025-Reefscape)

**Author(s):** James Micah Potter, Alexander Fitzpatrick Erickson, President Obama · **Type:** New / Refinement of [link] · **Project:** Robot / Tool · **Prompt run by:** · **AI & model:** · **PR:** · **Status:** Drafting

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
- **AI mistakes caught:** biggest mistake was using ai in the first place
- **What I learned:** 
- **Prompt lessons:** 

## Mentor Review
- **Reviewer / date:** · **Comments:**