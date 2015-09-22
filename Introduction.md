# Welcome to the lightwaverf-raspberrypi-qnap wiki!

This code currently sits on my QNAP and controls the lights and sockets in my home.

## Installation

Clone the code and import it into Eclipse as an existing maven project. Export the project as a runnable jar and copy the jar produced to your qnap or raspberry pi.

Run the jar using nohup (or screen if using QNAP), so that the program does not terminate when you quit terminal.

e.g. $> nohup java -jar lightwaverf.jar >> lightwaverf.log &

When the program starts, it will send the authenticate link command to the LightwaveRF box. Go to the actual box and press Yes to allow the device to control the lights.

## Configuration

Each Device or Function is a java object, but instead of creating a new Device() or new Function() directly in the code for each LightwaveRF device, it is specified in an XML file, which then creates the Device or Function at runtime. 

There are three XML files:

* function-beans.xml - This contains the possible functions that you can send to a lightwaverf device, such as F1 or F0 or Fdp30 for dimmers. You probably won't need to change much here

* device-beans.xml - These contain every device in your lightwaveRF home, and the code that represents it. For example:

    `<bean id="livingRoomCeilingLights" class="tom.lightwaverf.model.Device">`  
        `<property name="code" value="R1D1"/> `   
        `<property name="name" value="livingRoomCeilingLights"/>  `  
    `</bean>`

  creates a new Device called livingRoomCeilingLights with the code R1D1. This is Room 1 and Device 1. This room and device is set by LightwaveRF when you pair a socket or switch with the unit through the mobile phone app. I had to work out what LightwaveRF had assigned each device by sniffing the traffic sent from my phone to the lightwaveRF device.

* spring-beans.xml - This file contains the general setup

### Scheduling items

The spring-beans.xml configures the application.

`<property name="timesToTurnEverythingOff">`  
    `<list>`   
      `<value>13:00</value>`  
      `<value>09:00</value>`  
      `<value>23:50</value>`  
      `<value>04:00</value>`  
    `</list>`

This list contains times where anything scheduled will be turned off. For example, if you want to make sure that nothing is left on in your home after midnight. Times can be added or removed.

`<property name="itemsToPerformAtRandomTimes">`  
  `<list>`  
    `<bean class="tom.lightwaverf.model.RandomItem">`   
      `<property name="fromTime" value="01:00"/>`  
      `<property name="endTime" value="02:00"/>`  
      `<property name="device" ref="downstairsHallLights"/>`  
      `<property name="function" ref="6high"/>`  
    `</bean>`  

Add new beans to this list, to create a random event. For example, in the above event, every night the code will decide a random time between 01:00 and 02:00, and a random amount of time between 1 and 5 minutes to leave the function on. This gives an idea someone in the house is turning on/off lights at random times during the night.

All items in any of these lists can be removed to leave just <list></list> if no random items or all off times are wanted.

`<property name="itemsToSchedule">`  
 `			<list>`  
  `			 	<bean class="tom.lightwaverf.model.ScheduledItem">`  
   					`<property name="startTime" value="07:00"/>`  
   					`<property name="endTime" value="07:30"/>`  
   				`	<property name="function" ref="1low"/>`  
   			`		<property name="device" ref="bedroomLights"/>`  
  		`		</bean>`  
	`			`
  `				<bean class="tom.lightwaverf.model.ScheduledItem">`  
   					`<property name="startTime" value="17:30"/>`  
   					`<property name="delayStartTimeToSunsetIfSunNotSet" value="true"/>`  
   					`<property name="function" ref="1high"/>`  
   					`<property name="device" ref="livingRoomCeilingLights"/>`  
  				`</bean>`  
				
This list contains all Devices and Functions that are to be scheduled. The first example turns on the bedroom lights at 7AM and off at 7:30AM. You can omit the end time if the device is not to turn off (i.e. because another schedule is setting it brighter in half an hours time).

These definitions can be amended slightly depending on what's requried:

`<property name="endTime" value="17:30"/>`
`<property name="delayStartTimeToSunsetIfSunNotSet" value="true"/>`

Means that the lights will turn on at 17:30 for when you get home from work, unless the sun has not set. If the sun has not set, the lights will turn on when the sun sets instead, as to not be on for the hell of it.

`<property name="ignoreIfSunAlreadyRisen" value="true"/>`
`<property name="endAtSunriseIfSunriseBeforeEndTime" value="true"/>`

Means that starting this event will be ignored if the sun has already risen. I.e. in the mornings when you wake up, there will be no point in the summer turning on the lights to the house. Additionally if the sun rises whilst the lights are on, they can turn off, as to save power.

`<property name="onlyWeekdays" value="true"/>`

Means this device will activate only on weekdays (or weekends if that property is used).




