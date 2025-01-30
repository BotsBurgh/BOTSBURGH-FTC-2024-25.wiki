This is the specification on different hardware components, their names, their types, and their function.

## Motor

| Component    | Name       | Class         | Encoder | Port |
| :-------:    | :--:       | :---:         | :-----: | :--: |
| Red Wheel    | redWheel   | ```DcMotor``` | Y       | 0    |
| Green Wheel  | greenWheel | ```DcMotor``` | Y       | 1    |
| Blue Wheel   | blueWheel  | ```DcMotor``` | Y       | 2    |
| Scissor Lift | Lift       | ```DcMotor``` | Y       | 3    |

## Servo

| Component        | Name   | Class       | Port |
| :-------:        | :--:   | :---:       | :--: |
| Left Wheel       | LCW    | ```Servo``` | 0    |
| Right Wheel      | RCW    | ```Servo``` | 1    |
| Vertical Servo   | VServo | ```Servo``` | 2    |
| Horizontal Servo | HServo | ```Servo``` | 3    |
| Rack N Pinion    | RNP    | ```Servo``` | 4    |

## Digital 

| Component    | Name    | Class             | Port |
| :-------:    | :---:   | :---------:       | :--: |
| Min Lift     | minLift | ```TouchSensor``` | 0    |
| Max Lift     | maxLift | ```TouchSensor``` | 1    |

## I2C


| Component    | Name    | Class             | Port |
| :-------:    | :---:   | :---------:       | :--: |
| Color Sensor | CSensor | ```ColorSensor``` | 0    |



