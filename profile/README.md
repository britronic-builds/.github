# BriTronic

**Children line up pictures on a tablet, and a real model does exactly that.**

Drive, wait, sound the horn: a child from about 5 years builds a row of pictures, taps the green flag, and the train sets off. No reading needed.

[**Website**](https://britronic.com/en/) · [Deutsch](https://britronic.com/de/)

<img src="https://raw.githubusercontent.com/britronic-builds/bricode/main/docs/images/level1/running.png" alt="The editor on a tablet while a program runs: a row of picture tiles above with the current one highlighted, the tiles to choose from below" width="640">

## How it works

```mermaid
flowchart LR
  tablet["Tablet<br>build the row"] -- Wi-Fi --> m5["M5Stack<br>runs the program"] -- Bluetooth --> hub["Hub<br>battery box"] -- cable --> motor["Motor"]
```

An M5Stack is a small ready-made computer with a touch display, a speaker, Wi-Fi and Bluetooth. It can ride on the train, lie in your hand as a control panel or stand beside the track.

- **Free:** no subscription, no advertising. You only need the devices.
- **No cloud:** everything runs in your own Wi-Fi, without an account.
- **Open source:** all three projects are under the GPL-3.0.

## Projects

| Project | What it does | Written in |
|---|---|---|
| [**BriNode**](https://github.com/britronic-builds/brinode) | The firmware for the M5Stack. It holds everything together: display, sounds, Wi-Fi and the two other parts. **Start here to run a train.** | C++ |
| [**BriCode**](https://github.com/britronic-builds/bricode) | Programming with pictures: the editor on the tablet and the engine that runs the programs. Not tied to LEGO® products, it can also control your own robot. | TypeScript, C++ |
| [**BriSignal**](https://github.com/britronic-builds/brisignal) | Arduino and PlatformIO library that controls LEGO® Powered Up over Bluetooth from an ESP32. | C++ |

## Where we are

BriTronic is young. **Trains work today**, tried out with an M5Stack Core2, one train and one remote control. **Planned** are barriers and lamps, vehicles that steer, other models such as a Ferris wheel, and several M5Stacks that work as a team.

## Join in

Help is welcome, above all with:

- servos, stepper motors and LED strips, and connecting several M5Stacks ([BriNode](https://github.com/britronic-builds/brinode/issues))
- when-then rules, programming blocks and the simulator ([BriCode](https://github.com/britronic-builds/bricode/issues))
- testing more hubs, motors and sensors ([BriSignal](https://github.com/britronic-builds/brisignal/issues))

Please open a short issue before larger changes. You do not write software? Tell us which model your child would like to control, or what was unclear when you tried it.

---

<sub>LEGO® is a trademark of the LEGO Group, which does not sponsor, authorize or endorse this project.</sub>
