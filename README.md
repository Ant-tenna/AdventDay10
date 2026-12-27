# Snowflake Christmas PCB
 
A PCB shaped like a snowflake that lights up and blinks and plus a website to show it. This is the final project for HackClub's Advent event! So I mixed both Web Dev and Hardware for this project.
 
## The website
 
![Screenshot of the website](photos/screenshot.png)
 
It's a webpage made with plain HTML and CSS, JS wasn't necessary. You'll see the PCB on a folder, and below it the parts I used in the shape of polaroids. If you hover over a part and it zooms in and tells you what it does.
 
[Try it here!](https://ant-tenna.github.io/AdventDay10/)
 
## The PCB
 
The PCB turns its LEDs in a sequence to make the snowflake blink.

### BOM
| Component | Quantity | Value |
| --- | --- | --- |
| Through-hole LED | 10 | - |
| Decade counter IC | 1 | CD4017 |
| Timer IC | 1 | NE555 |
| Resistor | 2 | 470Ω, 47k |
| Polarized capacitor | 2 | 0.01µF, 10µF |
| Capacitor | 1 | 1µF |
| Pin header | 1 | 2-pin (power) |

 
### Schematic
 
![Schematic](photos/schematics.png)
 
### PCB
 
![PCB layout](photos/layout.png)

### 3D view
 
![3D view of the PCB](photos/PCB.png)

### Manufacturing Cost (JLCPCB)

- **PCB fabrication:** $2.00
- **Shipping:** $3.30
- **Total (before taxes and stuff):** $5.30


