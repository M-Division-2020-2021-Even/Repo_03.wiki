# 1.1 Introduction

Sorting is a process of arranging the items systematically. This process is required to be carried out in
various fields of daily life. Nowadays there is consumers demand for quality of the product. Sorting parameters may be size, color, weight etc. Among these, weight is something that we cannot predict or calculate only by visual inspection, unlike other parameters. The proposed system can be effective in the situations where weight of the object is the design metric to sort. In the courier companies, charges are incurred
depending upon the weight of the package, there is need to sort the packages on the basis of weight.


***


## 1.2 Construction

The proposed model mainly consists of mechanical components like a conveyer belt, DC motors, rollers
coupled with electronic components like load cell, microcontroller, circuit board and display. Out of the two DC
motors, one is used to rotate the input roller and the other actuates the collector bucket. The belt
is mounted over the rollers and the load cell is fitted under the top layer of belt with the help of metallic strips.
Electronic circuit board works together with load cell unit and is mounted on the base to guide both the motors for
rotation. At the end of the conveyor is a cylindrical bucket with three compartments, each representing a certain
range of weight. The Bucket is a rotary component driven by DC motor whose rotation is controlled by the
microcontroller.


***

## 1.3 Methodology

When an object is placed on the conveyor belt, it is sensed by the load cell which then generates an analog
output. The output voltage of load cell, which is analog, is proportional to the weight of the object. The analog
output is converted into a digital signal by an AD converter, before being sent to the arduino microcontroller. The
arduino then actuates the input DC motor (motor 1) which drives the roller and ultimately the conveyor belt. The
weight measured is displayed on a LCD provided on the base. Based on the weight of the object, the arduino
provides a signal to the stepper motor (motor 2) which results into a rotation by the desired number of steps. This
results into the object being collected in the appropriate section of the collector bucket.


***


## 1.4 Key Elements

* Conveyor Belt : Conveyor belt is mounted on the rollers. Conveyor belt system carries the objects till the
collector bucket and the object falls in the appropriate section.

![](https://github.com/M-Division-2020-2021-Even/Repo_03/blob/main/wiki_images/conveyor-belt-500x500.jpg)


* DC Motors : The DC motors work using direct current instead of alternating current. The motors are used to drive the
system i.e. the motor is coupled to the rollers on which the conveyor belt moves.

![](https://github.com/M-Division-2020-2021-Even/Repo_03/blob/main/wiki_images/dc-motor.jpg)



* Load Cell : Load cell is a mechatronic component which generates an analog output proportional to
weight. Load cell is mounted just below
the conveyor belt with the help of metal strips.

![](https://github.com/M-Division-2020-2021-Even/Repo_03/blob/main/wiki_images/stainless-steel-load-cell-500x500.jpg)




* Rollers : Rollers are made of acrylic fiber. The input roller receives the rotation from the DC motor and
drives the conveyor.

![](https://github.com/M-Division-2020-2021-Even/Repo_03/blob/main/wiki_images/1.jpg)


* Sensor - Proximity capacitive sensor is preferred for
Automatic sorting system . When the sensor senses the
object, it changes the capacitance value and detects the object.
It can detect all kinds of objects both metal and non metal,
easy to design, cost effective compare to the other sensors.
The control unit is received the signal from the sensors for
next process.

![](https://github.com/M-Division-2020-2021-Even/Repo_03/blob/main/wiki_images/download%20(1).jpg)

* HX711 module : HX711 is a precision 24-bit analog- to-digital converter (ADC) designed for weigh scales and industrial control applications to interface directly with a bridge sensor.

![](https://github.com/M-Division-2020-2021-Even/Repo_03/blob/main/wiki_images/download%20(2).jpg)



* Indicators: Indicators are used to monitor the system attributes to prescribed value or state condition and acts as an indicator signal, accident signal, fault signal if it is not accordance with system design.

![](https://github.com/M-Division-2020-2021-Even/Repo_03/blob/main/wiki_images/led.jpg)


* Electronics System - The electronic section comprises of
a micro controller that is integrated with a LCD and relay
units.


***

## 1.5 Force Sensor

A force sensor is another term used for a load cell or weight sensor. They are used to measure compression, force, strain and load. Many have internal strain gauges bonded to the metal structure which react to even the smallest compression causing a change in resistance and giving feedback on these results.

Force sensors come in various shapes and sizes and measure different capacities.

![](https://github.com/M-Division-2020-2021-Even/Repo_03/blob/main/wiki_images/gh.jpg)

### Applications:

* Scales – one of the most common uses for force sensors is scales. There are many different types of scales; counting scales, bench scales, hopper scales, platform scales, truck scales, belt scales – the list goes on. Force sensors are used to give reliable results when weighing various matter.

* On-board weighing – onboard weighing is involved in weighing the contents of a heavy goods or industrial vehicle whilst they are “onboard” the vehicle. This ensures the vehicles carry loads of maximum capacity, not too little which causes inefficiency and not over capacity which would be unsafe.

* Commercial Applications – some applications using force sensors you may have come into contact with; the scales at the self-service check out at a supermarket will include a force sensor to weigh the scanned shopping. Scales to weigh luggage at the airport is another force sensor application you may have come across.

* Medical Applications – force sensors are used within the medical industry. They are used for fluid monitoring applications, dialysis machines, endoscopic surgery, physical therapy equipment, orthopaedics and MRI devices. Force sensors for medical applications will require medical approvals.

* OEM – load cells are used for OEM applications in both high and low force environments

* Aerospace Applications – force sensors are used within aerospace for applications including; force feedback, flap detection, autopilot functions and within the flight data recorder.


***


Sources:

https://ijritcc.org/download/conferences/ICIIIME_2017/ICIIIME_2017_Track/1499064108_03-07-2017.pdf

https://ijritcc.org/download/conferences/ICIIIME_2017/ICIIIME_2017_Track/1499064108_03-07-2017.pdf

https://www.ijrte.org/wp-content/uploads/papers/v8i3/C4451098319.pdf

https://www.variohm.com/news-media/technical-blog-archive/force-sensor-applications

