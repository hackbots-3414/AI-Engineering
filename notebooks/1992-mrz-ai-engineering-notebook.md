# AI Engineering Notebook — 1992-BZ

<!-- How to use this notebook: see HOWTO-ai-engineering-notebook.md. Copy the entry below for each new challenge, and put the newest entry at the top. -->

---

# 2026-12-13 — Mr. Z's Art of the Possible

**Author(s):** Mr. Z · **Type:** New · **Project:** Robot · **Prompt run by:** · **AI & model:** · **PR:** · **Status:** Drafting

## Challenge
<!-- What problem, why it matters, who uses the result -->
Pattern Shooter logic after the 2026 codebase, but let's add additional explanation and testing opportunities.

**Out of scope:**
Other subsystems and commands

## Prompt
<!-- ✂️ Copy from here to "End of Prompt". The AI sees only this part. -->
Please create a Shooter subsystem for our robot.  

Only the Shooter is in scope.  Ignore other subsystems and commands.

### Context
<!-- What the AI can't guess: repo, existing files, design assumptions -->
Create code in the Hackbots' 2027 Preseason repo: https://github.com/hackbots-3414/2027_Preseason.git.  I have created a local branch, MrZShooterArtOfPossible.  My goal is to showcase how to ask AI (Claude) to produce robot code and various artifacts to assist with understanding, tuning, testing, triage, and match evaluation.

### Behavior
<!-- Steps, inputs → outputs, "when X, then Y", edge cases -->
We will use a Playstation 5 controller.  The Shooter should spin to a percentage of maximum setpoint based upon the position of the R2 trigger.  Full (100%) should be an initial maximum of 10 rotations per second for safety.  We'll ramp up from there.

PID constants and maximum RPS should be available on a dedicated tab in Elastic to reduce edit-compile-debug time.  Shooter current speed for motor 1 and motor2 should display on separate graphs, with the target speed overlaid in a different color.  

### Acceptance Criteria
<!-- Observable checks: normal behavior, failure modes, what must be visible on the dashboard -->
- R2 trigger causes motors to run in Glass and Elastic
- Elastic tab downloadable from the robot has working graphs overlaying actual RPS vs. demand RPS to assist with tuning
- Graphs can be zoomed and paused
- Automated unit tests have code coverage aligned with accepted software industry best practices
- Comments and documentation teach the Java, WPILib, and Hackbots best practices
- AdvantageScope shows the trigger being pressed, motor output values, and any alerts, odd behavior, or action taken due to a robot event, like a brownout or imminent brownout

### Constraints
<!-- Robot: WPILib / Phoenix 6 / best practices / IO layer / sim. Tool: platform -->
 - Motor 1 and Motor 2 use the TalonFX API.

### Components
<!-- One line each: Role · Part · CAN ID / port · limits · notes -->
- Assume the shooter is patterned after our 2026 robot, with motor IDs available here: https://github.com/hackbots-3414/2026_Rebuilt/blob/main/CompBot/src/main/java/frc/robot/subsystems/shooter/ShooterConstants.java
- Both motors face the same direction, with independent belts connecting to the flywheel axle
- Shooter motors normally are wired to the Rio CAN bus; 2026 may have used the CANivore for electrial convenience; Rio bus is preferred

### Safety
<!-- Current/soft limits, behavior when disabled or a sensor fails; no secrets or personal info -->
 - Borrow current limits from the Constants noted above
 - Disabled means motors do not and cannot run
 - Brownouts have bit the team before - disable the shooter for 2 seconds proactively just before battery voltage drops low enough to cause drivetrain "stutters".
 - If the shooter motors cannot reach the desired target speed within 2 seconds, alert the DriverStation
 - If the battery drops to 12.0 volts or below while the robot is disabled, alert the DriverStation and exit the robot program unless a formal FRC match is detected via the presence of the Field Management System


### How I Want the AI to Work
<!-- Paste prompt-library/standard-ai-instructions.md here, plus any additions for this challenge -->
In addition to the dashboard, please comment the code heavily and produce a README.md in the shooter package explaining the layout of the .java code within.  Include links to WPILib and Hackbots best practices where they have been applied.  Consider including diagrams, such as UML class, sequence, or others where they can enhance understanding.  We need to help our new-to-Java, new-to-Java-in-FRC, and returning veterans enhance their skills.  We do not have many opportunities to talk about design patterns, as one example that might benefit our more advanced students.  It may help to break up the document where the basics lead, and then indicators make clear where more advanced / in-depth explanation follows.

If you have suggestions for additional testing, tuning, triage, or otherwise helpful things to include on the Elastic dashboard tab, please include them.  In practice, we may find many of these things overkill, but for this exercise, let's showcase what's possible.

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
