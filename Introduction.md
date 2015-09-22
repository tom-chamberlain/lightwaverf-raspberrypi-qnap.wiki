# Welcome to the lightwaverf-raspberrypi-qnap wiki!

This code currently sits on my QNAP and controls the lights and sockets in my home.

## Installation

Clone the code and import it into Eclipse. Export the project as a runnable jar and copy the jar produced to your qnap or raspberry pi.

Run the jar using nohup (or screen if QNAP), so that the program does not terminate when you quit terminal.

e.g. $> nohup java -jar lightwaverf.jar >> lightwaverf.log &

When the program starts, it will send the authenticate link command to the LightwaveRF box. Go to the actual box and press Yes to allow the device to control the lights.

## Configuration

Each Device or Function is a java object, but instead of creating a new Device() or new Function() directly in the code for each LightwaveRF device, it is specified in an XML file, which then creates the Device or Function at runtime. 

There are three XML files:

* function-beans.xml - This contains the possible functions that you can send to a lightwaverf device, such as F1 or F0 or Fdp30 for dimmers. You probably won't need to change much here

* device-beans.xml - These contain every device in your lightwaveRF home, and the code that represents it. For example:

	`<bean id="livingRoomCeilingLights" class="tom.lightwaverf.model.Device">
		<property name="code" value="R1D1"/>
		<property name="name" value="livingRoomCeilingLights"/>
	</bean>`

asfasf