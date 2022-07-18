For the robotic actuator to perform grips, we need to power the motors in the arm in a coordinated manner. To enable this we built a programmable motor controller which can control up to 32 electric motors.

We believe this device and the software libraries written to command it, to be generally useful, and thus have provided the design for the controller and the software here for free.

![](https://github.com/janakagoon/kisa/blob/main/misc/images/controller-and-hand.png?raw=true)

![](https://github.com/janakagoon/kisa/blob/main/misc/images/controller-close-up.png?raw=true)

To build the controller you will need:



| | | |
|-|-|-|
| x1 | Raspberry Pi | ![](https://github.com/janakagoon/kisa/blob/main/misc/images/raspberry-pi-top-view.png?raw=true) |
| x5 | Eight relays 8-Layer Stackable HAT for Raspberry Pi from Sequant Microsystems. (https://sequentmicrosystems.com/products/raspberry-pi-relays-stackable-card) | ![](https://github.com/janakagoon/kisa/blob/main/misc/images/8-relay-board.png?raw=true) |
| 10 feet of wires. Ideally of 4 different colors. | Used to connect the relays in to H-Bridges, that control the motors. | ![](https://github.com/janakagoon/kisa/blob/main/misc/images/h-bridges-closeup.png?raw=true) |


The relay boards communicate with the raspberry pi via the I2C protocol. Each board has  3 jumper switches used to assign each board a unique device identifier. The boards can be assigned sequential IDs by setting their respective jumpers as shown:

![](https://github.com/janakagoon/kisa/blob/main/misc/images/relay-board-jumpers.png?raw=true)

The relay boards are then stacked on top of the Raspberry Pi, connecting to the Pi's GPIO connector pins.


The Raspberry PI OS comes with an I2C driver, however it is disabled by default and must be turned on, in the boot settings. See here for details: https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c

Once enabled, this device file will be created in the file system: `/dev/i2c-1`

An application running on the Raspberry Pi can get the state of a relay and turn a relay on/off by reading and writing byte values to and from an offset into this file. The offset is calculated using the board id - a number in the range of 0 and 5 - and the relay id, of each board - a number in the range of 1 and 8. The details on how to do this offset calculation is found in the github project shared below.

Pairs of relays are then wired together to make H-bridges which are then directly attached to the arm motors and an appropriate power supply.

We used this power supply: BMOUO 12V 30A DC Universal Regulated Switching Power Supply (https://www.amazon.com/gp/product/B01EWG6YT8).

Each relay board has 8 relays, so you can make 4 H-bridges on each board.

This power supply provides -12V and +12V connectors, so together they can power motors requiring 24V DC power source. 

The schematic of the H-Bridge:

![](https://github.com/janakagoon/kisa/blob/main/misc/images/relay-schema.png?raw=true)

You will need to wire together pairs of relays on each board as shown, according to the above schema:

![](https://github.com/janakagoon/kisa/blob/main/misc/images/detail-relay-to-h-bridge.png?raw=true)

* Relay 1 and relay 2's +12 volt connector - the red wires - are connected together and then plugged in to the power supply's +12 connector
* Relay 1 and relay 2's -12 volt connector - the blue wires - are connected together and plugged in to the power supply's -12 V connector
* The relay 1's COM connector - the white wire - and relay 2's COM connector - the black wire - are connected to the motor's terminals.

WARNING! WARNING! WARNING!

Plugging in the COM wires in to the power supply will destroy the relay board!

So make sure you don't do that accidentally.

WARNING! WARNING! WARNING!

### Control Software

To set and get a relay, start from this file:

```
https://github.com/janakagoon/kisa/blob/main/lib/relay.go
```

The data types for defining H-bridges and motors as high level objects, see here:

```
https://github.com/janakagoon/kisa/blob/main/lib/motion.go
```

This was specific to the robotic end actuator, but you could probably copy and past most of it for other applications. 
