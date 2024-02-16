# Lab 5 Report - The Brain: Microcontrollers

Group members:
* Anastasia Myers
* Lauren Shackleford
* Rebecca Stacy

Date: 2/15/2024

## Summary

The purpose of this lab was to introduce the use of microcontrollers. We worked with a red board, which was controlled using Arduino software. The goal of this lab was to create and control several circuits. The first circuit created was to demonstrate the ability to control voltage output through the red board which caused an LED to blink. The second and third circuits utilized live data collected from the circuit to determine how much voltage should be supplied to the LED. For example, in circuit three a photoresistor was used to create a circuit where the LED would only turn on when the environment was dim. This lab helped us feel more confident using microcontrollers to control circuits. The most interesting part of this lab was creating circuits that would utilize real-time data to change the amount of voltage supplied to the LED.

## Equipment

- Oscilloscope: Tektronix TDS 2012
- Alienware laptop running Arduino IDE
- Resistor: 330kΩ, 10kΩ
- SparkFun Inventor's Kit
  - RedBoard
  - Photoresistor
  - LED
  - 10kΩ Potentiometer 
  - Button

## Testing, Design, and Methods

### Part 1 - Blinking an LED

1. Construct the circuit below on a breadboard, connecting to the correct RedBoard ports.

| ![Circuit 1](https://github.com/laurshack/BAE305-SP24-Lab5/blob/main/circuit1.png) |
| :--: |
| *Figure 1* - Circuit 1 |

2. Connect Arduino IDE-capable laptop to RedBoard. 

3. Open blink program which is included with Arduino IDE. (File>Examples>Basics>Blink) 

4. Manipulate the LED's delay until the LED appears to no longer be flashing and record the associated value. The modified code looked like the following:
                    
```
 void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);  
  delay(1000);                      
  digitalWrite(LED_BUILTIN, LOW);   
  delay(1000);                      
}
```

### Part 2 - Controlling an LED with a potentiometer 

1. Construct the circuit below on a breadboard, connecting to the correct RedBoard ports.

| ![Circuit 2](https://github.com/laurshack/BAE305-SP24-Lab5/blob/main/circuit_2.png) |
| :--: |
| *Figure 2* - Circuit 2 |

2. Open the Analog Read Serial program which is included with Arduino IDE. (File>Examples>Basics>AnalogReadSerial)

3. Manipulate the provided code to create a code where the LED blinking speed is changed by the amount of voltage from the potentiometer. The modified code looked like the following:

```
void setup() {
  Serial.begin(9600);
}

void loop() {
  int sensorValue = analogRead(A0);
  Serial.println(sensorValue);
  delay(1);  
   digitalWrite(LED_BUILTIN, HIGH);  
  delay(sensorValue);                      
  digitalWrite(LED_BUILTIN, LOW);   
  delay(sensorValue);     
}
```

### Part 3 - Controlling an LED with a photoresistor

1. Construct the circuit below on a breadboard, connecting to the correct RedBoard ports.

| ![Circuit 3](https://github.com/laurshack/BAE305-SP24-Lab5/blob/main/circuit4.png) |
| :--: |
| *Figure 3* - Circuit 3, Version 1 |

2. Using the Analog Serial Program (File>Examples>Basics>AnalogReadSerial) read voltage across the photoresistor.

3. Edit the code so the LED turns on or off depending on the photoresistor's input. The modified code looked like the following:

```
void setup() {
  Serial.begin(9600);
}

void loop() {
  int sensorValue = analogRead(A0);
  Serial.println(sensorValue);
  delay(10);  
   digitalWrite(LED_BUILTIN, HIGH);  
  delay(sensorValue);                      
  digitalWrite(LED_BUILTIN, LOW);   
  delay(sensorValue);     
}
```

4. To visualize Ohm's Law, modify the circuit to look like the following.

| ![Circuit 3](https://github.com/laurshack/BAE305-SP24-Lab5/blob/main/circuit5.png)|
| :--: |
| *Figure 4* - Circuit 3, Version 2 |


### Part 4 - LED dimmer using PWM

1. Construct the circuit below on a breadboard, connecting to the correct RedBoard ports. The LED pin must be PWM capable.

| ![Circuit 4](https://github.com/laurshack/BAE305-SP24-Lab5/blob/main/circuit_pwm.png)|
| :--: |
| *Figure 5* - Circuit 4 |

2. Using the Analog Serial Program (File>Examples>Basics>AnalogReadSerial) read voltage across the potentiometer.

3. Map the value of the Potentiometer. The code used looks like the following:

```
void setup() {
  Serial.begin(9600);
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  int sensorValue = analogRead(A0);
  Serial.println(sensorValue);

  int brightness = map(sensorValue, 0, 1023, 0, 255);

   digitalWrite(LED_BUILTIN, sensorValue);  
  delay(10);                       
     
}
```

## Results
### Part 1
a. This program turns the LED on for one second, and then off for one second, repeatedly. 

b. There are two major sections of this program: the setup section, which runs once when the board receives power, and the loop, which runs repeatedly forever. 
 
| ![image](https://github.com/laurshack/BAE305-SP24-Lab5/assets/156240511/ded635dd-d98b-45a1-a037-b5257dd023ba) |
| :---: |
| *Figure 6* - Circuit running the original blink program |


### Part 2

The delay of the blinking LED increased with increasing resistance from the potentiometer.

| ![image](https://github.com/laurshack/BAE305-SP24-Lab5/assets/156240511/27d8826b-f25f-4c3d-918e-db7050ceea53) | 
| :--: |
| ![image](https://github.com/laurshack/BAE305-SP24-Lab5/assets/156240511/dda6b293-4dc9-4473-af88-d64cf9c3e76e) |
| *Figure 7* - Turning the potentiometer to decrease resistance led to more rapid blinking |

| ![image](https://github.com/laurshack/BAE305-SP24-Lab5/assets/156240511/028b4bef-3255-4962-be6d-b5f9561a8a8d) |
| :--: |
| *Figure 8* - Serial Monitor outputs |

### Part 3

- When trying different objects to block the light on the photoresistor, the minimum analog value detected was 3, and the maximum was 910.

![image](https://github.com/laurshack/BAE305-SP24-Lab5/assets/156240511/d3c78a41-65ee-44f4-84c6-60f14ecdb940)
| :--: |
| *Figure 9* - Blocking photoresistor with finger |

![image](https://github.com/laurshack/BAE305-SP24-Lab5/assets/156240511/99a3c52e-5f87-428a-a3f3-7da9010c21f2)
| :--: |
| *Figure 10* - LED turned on once the lights in the room were off |

> See discussion question 3 for final circuit

### Part 4
> See discussion question 4


## Discussion

#### Discussion question 1: Your LED flashes with a delay from the uploaded code. Decrease this delay until the LED just stops blinking. That is, the point where the light is still blinking, but appears to stay constantly illuminated.

a. What is the value of your delay now?

> The value of our delay is 10 counts. 

b. What field may this “persistence of vision” play a greater role in?

> Persistence of vision is used in animation because it allows animators to use less frames to still produce smooth and lifelike movement. 


#### Discussion Question 2:
a. What is the difference between an analog and a digital signal? b. In your lab report, list a few examples of real-world examples which can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal?

> Analog signals are continuous and can take an infinite number of values that can become infinitely more precise. Most things measured in the real world are analog, such as temperature, time, length, and color. 

> Digital signals use discrete values or steps. Many digital signals convey only on or off, but they can have many values as long as there are less than infinity. 


c. What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?
 > Moving the potentiometer allowed higher or lower current to pass through, therefore increasing or decreasing the refresh rate of the serial monitor along with the brightness of the LED. 

#### Discussion Question 3:
a. Does the LED turn on immediately after blocking the light? What about when you remove the object
blocking the light, does the LED turns of immediately? (*this question refers to the circuit in figure 3*)

> With the original delay settings, the LED does not turn on and off immediately. However, we can change the delay so that it does react immediately. 

b. What happens when you place your finger over the photoresistor? (*this question refers to the circuit in figure 4*)
> The new LED dims when you place a finger on the photoresistor. 


| ![image](https://github.com/laurshack/BAE305-SP24-Lab5/assets/156240511/773a84ab-f19b-4c78-886c-1699de3ce4b4)|
| :--: |
| ![image](https://github.com/laurshack/BAE305-SP24-Lab5/assets/156240511/df0a1090-cdf5-44db-b807-841bea315596) |
| *Figure 11* - New LED dims when finger blocks the photoresistor |


c. How does this help you visualize Ohm’s Law? (*this question refers to the circuit in figure 4*)
> This demonstrates Ohms law because covering the photoresistor increases its resistance, which also increases the voltage drop across the photoresistor, and therefore means less voltage is getting through to the LED. 



#### Discussion Question 4: Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer. 
> When the knob of the potentiometer is turned, the LED dims and brightens. The signal on the oscilloscope changes as shown below: 

| ![image](https://github.com/laurshack/BAE305-SP24-Lab5/assets/156240511/a6fd5764-e1c0-4139-aa78-df05ce14c0d7) |
| :----: |
| *Figure 12* - Potentiometer turned to higher R |

| ![image](https://github.com/laurshack/BAE305-SP24-Lab5/assets/156240511/fb368218-ed3d-4960-9d3b-1123e57d0a6b) |
| :----: |
| *Figure 13* - Potentiometer turned to lower R |


## Conclusion

This lab introduced us to the microcontroller. A microcontroller is defined as a compact device that has a processor, memory as well as input and output capabilities. The microcontroller we worked with in the lab was a RedBoard. This lab also introduced us to the Arduino IDE software which can be used to create circuits capable of reacting nearly instantaneously. A few other components that we worked with included a potentiometer and a photoresistor, both of these components are capable of producing variable voltage outputs. This capability was used to create circuits that changed based on measured voltage. We also worked with Pulse width modulation (PWM) to generate analog signals derived from digital code. 

In this lab, the most important skills we learned were coding with Arduino IDE, and integrating the code into a circuit. These skills will be applicable to our final project in particular where we plan on using several electrical components which will be controllable through Arduino IDE code. For example, in our project, we could use the Arduino IDE program along with a motor to control the motor's movement based on voltage.
