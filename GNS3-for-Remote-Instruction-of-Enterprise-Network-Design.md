# Topic
This project will design, develop, and implement an open-source GNS3 solution to provide remote instruction of an Enterprise Network Design course. This will include individual student ability to design, manage, and maintain an emulated enterprise network. The solution will support alignment with the Internetworking Hierarchical Model.
# Overview
Course instruction in Enterprise Network Design has traditionally used a combination of hardware labs and Cisco Packet Tracer emulation software.  While this is sufficient for covering the topics and providing opportunity for network skill development, there are limitations to both resources.
## Hardware Labs
Labs utilizing enterprise-equivalent network hardware are a preferred method of instruction. They offer the student the closest to "real-world" scenarios and provide experiences such as physical troubleshooting, real-time administration, and device interconnection which are difficult to parallel in emulators.  However, there are limitations to relying solely on hardware labs. 
* **Design Time**: Designing network using hardware is slower than emulators.  Changes require a physical reconfiguration as well as waiting for boot times, initialization and convergence
* **Implementation Time**: Configuration and testing of hardware takes longer than working with emulators
* **Scale:** Providing enough hardware for all students to mirror an enterprise network is a challenge
* **Remote Instruction**: Hardware labs require students to have physical access to the devices and/or a space to set them up. This is a challenge for distance learning as well as students who may have limited access to a campus lab. The COVID-19 pandemic of 2020 has introduced further complications and may require additional instances of remote instruction.
## Cisco Packet Tracer
Cisco Packet Tracer is a popular and easy to use network emulator. It is effective at teaching general networking concepts.  It is also a standalone and self-contained application that can be installed on most workstation platforms. However, there are limitations in using Packet Tracer for more complex networking and enterprise design topics. 
* **Cisco Proprietary**: A significant limitation is that Packet Tracer only includes Cisco devices.  This prevents students from designing and configuring multi-vendor networks 
* **Limited Device Selection**: Packet Tracer only includes a small subset of Cisco devices.  While these include a range of technologies (switches, routers, wireless, VOIP...), they are not updated regularly.  Many current Cisco platforms and device categories are not included
* **Limited Configuration Options**: On many devices, Packet Tracer does not include the full range of configuration options.  As the tool is an emulator, it does not directly reflect interaction with an OS.
# Topic Decomposition
* [[GNS3 for Remote Instruction Decomposition]]