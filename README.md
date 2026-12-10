<p align="center"><img src="images/frogtech.png" width="160" alt="FrogTech"></p>

# FrogTech Universal First Officer

A voice-controlled first officer for **Microsoft Flight Simulator 2024**, for the **iniBuilds Global** and the
**Working Title Praetor 600**. *(Formerly FrogTech Global First Officer.)*

You fly as captain. He is your pilot monitoring: he runs the flows and checklists, makes the standard
callouts, turns the flight control panel knobs and presses the buttons when you ask, and calls the
flight mode changes. Each aircraft has its own procedures and phraseology from its operating manual.

![The Flight page](images/flight.png)

## Download

Get the latest zip from the **[Releases](../../releases)** page. Version 2.0.0 is a beta.

## What you need

- Windows 10 or 11, 64-bit
- Microsoft Flight Simulator 2024 with the iniBuilds Global or the Working Title Praetor 600
- The free [MobiFlight WASM module](https://github.com/MobiFlight/MobiFlight-WASM-Module/releases) in your Community folder, so the knobs turn and the overhead switches move
- A microphone, ideally a headset
- Windows speech recognition for English (United States), which is part of Windows

## Install

1. Unzip the download anywhere you like.
2. Run `GlobalFO.App.exe`. The first time, Windows may say *Windows protected your PC*: choose **More info**, then **Run anyway**.
3. Copy `frogtech-efb-fo` from the `EFB app (MSFS Community folder)` folder into your MSFS Community folder and restart MSFS. **Open the FrogTech app on the EFB tablet once each session**: it links the sim's avionics to the first officer (in the Global, the FMS speeds, CAS calls and checklist ticks need it) and shows the phase of flight, your next calls, the briefing and every command, which is handy in VR.

Nothing is installed into Windows. To remove it, delete the folder.

## What he does

- **Talks like a crew member.** A natural voice that runs on your PC, no internet needed. Standard calls: thrust set, airspeed alive, 80 knots, V1, rotate, positive rate, one thousand to go, approach callouts. *"Reject, reject"* stops the take-off calls.
- **Flies the flight control panel for you.** Heading, altitude, speed, vertical speed, flight path angle, course and every mode, turning the real knobs click by click. Say *"bug heading two seven zero"* or *"climb flight level three five zero"*.
- **Flows and checklists.** Safety check, cockpit preparation, engine start, taxi, takeoff, climb, descent, approach and shutdown, read-and-do or challenge-and-response as in the manual. *"Pause the checklist"* and *"resume the checklist"* when you need a minute.
- **The Global's own avionics.** He reads the FMS take-off and landing speeds, warns of red CAS messages on the take-off roll and approach, and ticks each item on the aircraft's electronic checklist as it's done: bring the checklist up, call for it, and he reads it.
- **The Praetor's cabin crew.** Optional automatic cabin lighting through the flight: up for boarding, dimmed for a night take-off and landing, set for the cruise and for sleep on a night flight.
- **Configuration with proper calls.** *"Flaps six"* is speed checked, and he says *"Flaps six indicated"* once the flaps are actually there.
- **SimBrief briefings.** *"Load the flight plan"*, then *"departure briefing"* or *"approach briefing"*.
- **Works with ATC programs.** Bind your SayIntentions or BeyondATC push-to-talk and he ignores what you say to ATC.
- **Natural phrasing.** Say things the way you would in the cockpit, ICAO numbers included.

The full list of commands, procedures and checklists is in the reference PDF that comes with the download.

---

FrogTech Universal First Officer is an independent add-on. It is not made by, or affiliated with, iniBuilds,
Working Title, Bombardier, Embraer or Microsoft.
