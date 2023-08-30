[index](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)  >>   Swarm Intelligence

<br>

<div align="justify"> 

Swarm intelligence was first introduced by Gerardo Beni and Jing Wang  [14] in 1989, in their work “Swarm Intelligence in Cellular Robotic Systems” to define a branch of computational intelligence based on the principles of decentralized self-organization, where a multitude of autonomous machines interact locally and dynamically within their environment and among themselves to achieve emergent, coherent behaviors. Inspired by the intricate patterns observed in the natural behaviors of social organisms like ants, bees, and birds [13,60], swarm intelligence emphasizes the absence of central control and the reliance on simple machine-level rules that lead to the emergence of sophisticated and adaptive collective behaviors. This phenomenon encompasses concepts of adaptability, resilience, and scalability, as it enables the system to effectively respond to environmental changes while maintaining robustness in the face of individual machine perturbations. Five key characteristics that define swarm intelligence are:
1.	There is no central control or master device directing the actions of individual machines. Instead, each machine follows simple rules based on local information.
2.	Complex behaviors and patterns emerge from the interactions between individual machines, without any global plan or pre-determined structure.
3.	Swarm systems are often capable of adapting to changes in their environment or task requirements by adjusting their behaviors based on local feedback.
4.	Swarm systems are generally resilient to failures of individual machines, as the collective behavior can still function effectively even if some machines are removed or compromised.
5.	Swarm systems can be scaled up or down easily, as they do not require centralized coordination and can maintain their efficiency as the number of machines changes.

Swarm intelligence draws upon the idea that complex and intelligent behaviors can emerge from the interactions of simple, individual entities. This concept has inspired various computational and algorithmic approaches that seek to harness the power of collective decision-making and problem-solving. Applications of swarm intelligence can be found in various fields, including robotics, optimization, computer science, and engineering. 

The proposed data acquisition hardware electronics, SDAD, is able to connect among each other, in a swarm-like manner using Bluetooth or WIFI mesh communication protocols. The mode of operation is based on the simple principles mentioned above where the collective common objective is the one of doing UFPID validation and authentication using data redundancy and sharing of computational resources.

<p align="center">
    <img src="https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/blob/main/media/paper1/Figure%201%20%E2%80%93%20Swarm%20Network%20Architecure%20for%20an%20Experimental%20Setup%20with%205%20Specimens%20in%20one%20Site.png" width="100%">
</p>

## 4.1	Swarm Network Infrastructure

An important consideration to make when prototyping a smart data acquisition device is the network structure, and how smart devices connect and transmit collected sensor data measurements to a database (DB), in particular time dependency in measurements, and how it affects the parameters in an experimental setup when need to be related by time proximity.

When requesting data measurements through a network, there is a time delay known as latency. This delay starts with the time it takes for a smart device's microcontroller unit (MCU) to process the request for sensor measurement and acquire a digital or analog sensor value (Data Acquisition, DAQ). Latency also occurs during the transmission through the RF transmitter to another device (a gateway, access point, or any other) and when the data packet is forwarded over an IP network until delivered to the end-user application for processing. A. Pötsch et al. [16] found end-to-end delays of 400 ms for low transmission distances, and above one second for long transmission distances above 15 km. This poses an additional challenge when synchronizing experimental sensor data values among devices connected to the swarm network. 

<br>

## 4.2	Time Synchronization 

<br>

## 4.3	Mesh Network

<br>

# 
<div align="center">


[Experimental Data Authenticity and Trustworthiness](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Experimental-Data-Authenticity-and-Trustworthiness)  <<  **Swarm Intelligence** >>  [Proposed Smart Data Acquisition Device](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Proposed-Smart-Data-Acquisition-Device-for-Autonomous-Cooperation)

</div>

#

<br>

</div>
