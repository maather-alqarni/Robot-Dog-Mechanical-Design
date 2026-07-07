# Robot Dog - Mechanical Design

![Robot Dog](Robot%20Dog.png)

This project presents a simple quadruped robot (robot dog) designed to demonstrate basic robotics concepts such as movement, balance, and mechanical structure. The robot uses four legs and a simple walking pattern to achieve stable motion.

---

## 📌 Specifications
- Number of legs: 4  
- Joints per leg: 2  
- Total joints: 8  
- Degrees of Freedom (DOF): 8  

Each leg includes a hip joint for movement and a knee joint for bending.

---

## ⚙️ Motors
The robot uses servo motors to control each joint:
- One motor per joint  
- Total motors: 8  

Servo motors are chosen because they are easy to control using PWM signals and are compatible with microcontrollers like Arduino.

---

## 🔋 Power System
The robot is powered using a Li-Po battery:
- Voltage: 11.1V  
- A voltage regulator is used to provide safe voltage to the motors  

---

## 📊 Torque Calculation
The torque is calculated based on the robot’s weight and leg length:
- Load per leg: 0.5 kg  
- Leg length: 0.1 m  

The required torque is approximately:
- ≈ 1 N·m per joint (with safety factor)

---

## 🚶 Gait (Walking Method)
A simple walking method is used where:
- One leg moves at a time  
- The other three legs remain on the ground  

This ensures good balance and stability, although the movement is slower.

---

## 🎯 Project Goal
The goal of this project is to design a simple and stable quadruped robot that helps in understanding the basics of robotics, including motion, control, and mechanical design.


## 📷 Model
The figure above shows the basic structure of the robot dog, including the legs and joints.
