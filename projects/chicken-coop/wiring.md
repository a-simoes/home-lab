# Wiring

## Overview

```mermaid
flowchart LR
  GRID["Grid<br/>230 VAC"]
  MCB["Breaker 2P C10A<br/>protection and isolation"]
  PSU["Power supply<br/>230 VAC to 12 VDC"]
  SHELLY["Shelly Plus Uni"]
  CH1["Relay CH1<br/>NO to +12V<br/>NC to GND"]
  CH2["Relay CH2<br/>NO to +12V<br/>NC to GND"]
  CH3["Relay CH3<br/>NO to +12V"]
  MOTOR["Linear actuator"]
  VALVE["Water valve"]

  GRID -->|L, N| MCB
  GRID -->|PE| PSU
  MCB -->|L, N| PSU
  PSU -->|+12V, GND| SHELLY
  PSU -->|+12V, GND| CH1
  PSU -->|+12V, GND| CH2
  PSU -->|+12V| CH3
  PSU -->|GND| VALVE
  SHELLY -->|O1 to IN1| CH1
  SHELLY -->|O2 to IN2| CH2
  SHELLY -->|O1 to IN3| CH3
  CH1 -->|COM| MOTOR
  CH2 -->|COM| MOTOR
  CH3 -->|COM| VALVE
```

## Detailed wiring

The 12 V side, terminal to terminal, starting at the supply output. Everything upstream of
V+ and V- is in the overview. Shelly markings are the ones printed on its leads.

```mermaid
flowchart LR
  subgraph SUP["Power supply"]
    SVP["V+"]
    SVN["V-"]
  end

  P12(["+12 V rail"])
  GNDR(["GND rail"])

  subgraph SH["Shelly Plus Uni"]
    VAC1["VAC1"]
    VAC2["VAC2"]
    O1A["OUT 1 a"]
    O1B["OUT 1 b"]
    O2A["OUT 2 a"]
    O2B["OUT 2 b"]
  end

  subgraph RB["Relay board, active high"]
    DCP["DC+"]
    DCN["DC-"]
    IN1["IN1"]
    IN2["IN2"]
    IN3["IN3"]
    C1C["CH1 COM"]
    C1NO["CH1 NO"]
    C1NC["CH1 NC"]
    C2C["CH2 COM"]
    C2NO["CH2 NO"]
    C2NC["CH2 NC"]
    C3C["CH3 COM"]
    C3NO["CH3 NO"]
  end

  subgraph ACT["Linear actuator"]
    MA["wire A"]
    MB["wire B"]
  end

  subgraph WV["Water valve"]
    VA["terminal 1"]
    VB["terminal 2"]
  end

  SVP --> P12
  SVN --> GNDR

  P12 --> VAC1
  GNDR --> VAC2
  P12 --> DCP
  GNDR --> DCN

  P12 --> O1A
  O1B --> IN1
  O1B --> IN3
  P12 --> O2A
  O2B --> IN2

  P12 --> C1NO
  GNDR --> C1NC
  P12 --> C2NO
  GNDR --> C2NC
  C1C --> MA
  C2C --> MB

  P12 --> C3NO
  C3C --> VA
  GNDR --> VB
```

## Unused terminals

Nothing connects to the Shelly's `+5 VDC`, `GND`, `IN1`, `IN2`, `ANALOG IN`, `COUNT IN`,
`DATA` or `SENSOR VCC`. Channel 4 of the relay board is spare.

The two digital inputs staying free is what leaves room for door position sensing later.

## Motor states

The two relays reverse polarity across the motor.

| CH1 | CH2 | Motor A | Motor B | Result |
|----|----|---------|---------|--------|
| off | off | GND | GND | stopped |
| on | off | +12V | GND | opens |
| off | on | GND | +12V | closes |
| on | on | +12V | +12V | stopped |

No combination connects +12 V to GND, so no state shorts the supply. If the door moves the
wrong way, swap the two motor leads.

## Limit switches

The actuator carries its own end of travel switches. They sit inside the body and cut the
motor when the shaft reaches either end of its 500 mm stroke.

No external end stop sensor is fitted, and this is deliberate. Stopping the motor is a
job for the mechanism, not for a script. A software end stop fails when the Shelly loses
power, reboots mid travel, or runs a schedule it should not, and the actuator then drives
itself into its own frame.

**This is a hard requirement.** Any actuator used in this build has integrated limit
switches.

What the switches do not do is report anything. They act on the motor alone, so the
Shelly cannot tell from them whether the door is open, shut, or stopped halfway on an
obstruction.

## Notes

- Earth reaches the power supply input and stops there. Everything downstream is 12 V
  with no earth.
- Relay inputs are active high.
- The breaker is the only protective device in the build.
