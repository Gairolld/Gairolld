### Hi there, I'm Ethan

# About Me
I'm a 5th year computer engineering student at the University of Florida with a huge interest in all things robotics! I hope to one day be apart of the space industry and below are some projects I've done to help me learn along the way 😄.

# Projects

## InvestiGator 10 - Spring 2026 - Present
InvestiGator 10 is the most recent autonomous drone developed at UF's Machine Intelligence Lab. It recently competed in RobotX 2026 in Singapore, and was able to secure the team points for its successful autonomous behavior. My first work on the drone was testing different onboard hotspot ranges to try and find the best fit to not lose connection during a flight. I then became the drone lead at the beginning of 2026 where I took over autonomous development, testing, and documentation. That included managing juniors with electrical and software tasks, improving GPS movement checks, configuring autonomous yawing, and creating 6 readiness missions to prove that InvestiGator 10 was ready for RobotX 2026.
<p align="center">
  <img width="281" height="211" alt="image" src="https://github.com/user-attachments/assets/e8450071-550c-4e86-881a-ac2f2dc2c8de" /> 
  <img width="374" height="211" alt="drone-spin" src="https://github.com/user-attachments/assets/0b095ffe-77f0-4182-9828-602f5a63a188" />
</p>

## Ceramnote - Fall 2025
Ceramnote is a digital database for more than 10,000 ceramic test pieces used at the Kyoto Institute of Industrial Technology and Culture (KIITC). My team continued work that was started by the team from the semester before us, our contribution was making sure the software was easy to install and easy to use. I achieved these by containerizing all the software into Docker and creating one-line install commands for Linux and Windows computers used by KIITC. Then I moved on to conducting most of the user testing for insight on how easy how GUI was to use, and with this information I assigned priority to different tasks and gave out tasks to my team of 4.
<p align="center">
  <img width="392" height="261" alt="image" src="https://github.com/user-attachments/assets/5cc61a16-2e9b-48ff-8df0-8d902a62383c" />
  <img width="348" height="261" alt="image" src="https://github.com/user-attachments/assets/909c761c-0666-44be-9dc3-261ac303f199" />
</p>

## 3D Print Preview - Fall 2024
3D Print Preview is a robot arm with 3 degrees of freedom along with a custom slicer that takes in G-Code from a .STL and reduces it to a simpler light path for an LED on the end of the arm. Paired with a camera taking long exposure images, a 3D representation could be created of a model without printing it. This research project was a proof of concept that if visited again would be able to create to-scale light drawings in any environment.
<p align="center">
  <img width="246" height="250" alt="image" src="https://github.com/user-attachments/assets/d38dc338-efab-44b6-a7d7-d9de69d57cdc" />
  <img width="646" height="931" alt="image" src="https://github.com/user-attachments/assets/f9bb0abb-ceff-4ebb-822c-71d7e1c833dd" />
</p>

# Smaller Projects

## SubjuGator 9 - Spring 2025 - Present
SubjuGator 9 is the unmanned underwater vehicle from the Machine Intelligences Lab for the RoboSub and RobotX competitions. My first contributions to this vehicle was creating a battery monitor board that used an ADC and a ROS2 node to read the current voltage and keep a running average that when dropping under a threshold would call the software kill service to cut power to all the thrusters. Next I created the ROS2 node that could be configured to the gripper, dropper, and torpedo launcher with services that could run each mechanism from any directory reducing the testing time by 2 minutes for every test.
<p align="center">
  <img width="335" height="250" alt="image" src="https://github.com/user-attachments/assets/a7fbc826-ea3c-4ad4-984b-9516c8acfc29" />
  <img width="515" height="250" alt="image" src="https://github.com/user-attachments/assets/c1617e76-8ac8-4f77-9ea5-e073f272a8a4" />
</p>

## Wifi Notifier - Fall 2024
I made this on a whim when my apartment's WIFI was out for a couple days and I wanted to be able to know when they would fix it if I was out of the house. This would be hosted on any machine that could connect to the network when it was fixed and I used a loop to check if I could get a response from google. Then I break and used Pywhatkit to open a WhatsApp message to the household and send a message that was back online.
