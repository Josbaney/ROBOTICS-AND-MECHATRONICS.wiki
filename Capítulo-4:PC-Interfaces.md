

# **4 PC Interfaces**


***
In order to be able to program a robot for repetitive tasks or to integrate
with sensors like cameras, we need to be able to connect the robot to a con-
troller. We will use a PC as the robot controller for some robots in this book.
Therefore, we need to interface the robot with a PC. There are many ways
the robot can be connected to a PC. We can control the robot using relays by
developing a sensor board that connects to some computer port, such as the
parallel port or a USB port or a serial port. Serial ports are getting obsolete,
so we will not discuss those in detail. In order to develop interface, we need
to know how the parallel port works and how we can use it to connect to the
robot. This is discussed below.
# **FTDI**
El adaptador de USB a serie Pololu es una unidad pequeña que facilita la conexión de un proyecto de microcontrolador a una PC. Puede conectar el adaptador directamente a un microcontrolador sin un convertidor de nivel RS-232 a TTL. Es compatible con USB 2.0 y funcionará con sus programas existentes que interactúan con un puerto serie.

<img src="https://github.com/Josbaney/ROBOTICS-AND-MECHATRONICS/blob/master/ELECTRONICA/HARDWARE/COMPONENTES/IMAGES/USB01A.gif" 
width="300" align="center">



# **TABLA**
| Hardware  | Description |
| ------------- | ------------- |
| [ARDUINO](https://store.arduino.cc/usa/arduino-nano) |  Arduino Nano 
| [Rhino 1750mAh 2S 7.4v 20C Lipoly Pack](http://www.hobbyking.com/hobbyking/store/__7312__Rhino_1750mAh_2S_7_4v_20C_Lipoly_Pack.html) | Rhino 1750mAh 2S 7.4v 20C Lipoly Pack |
| [12 x Turnigy TGY-1269HV Titanium](http://www.hobbyking.com/hobbyking/store/__19920__Turnigy_8482_TGY_1269HV_Titanium_HV_BB_DS_MG_Servo_21kg_0_16sec_57g.html?strSearch=1269) | Turnigy 1269HV Digital Titanium Gear Servo 21kg / 0.16sec / 57g. |
| [Carbon Fiber Square Tube 750x10mm](http://www.hobbyking.com/hobbyking/store/__26194__Carbon_Fiber_Square_Tube_750x10mm_UK_Warehouse_.html) | Carbon Fiber Square Tube 750x10mm. |
# **CODIGO**

```verilog
//-- Fichero setbit.v
module setbit(output A);
wire A;
    
assign A = 1;
    
endmodule

```
# **IMAGEN**
<img src="https://github.com/Josbaney/ROBOTICS-AND-MECHATRONICS/blob/master/ELECTRONICA/HARDWARE/COMPONENTES/IMAGES/NanoPC.jpg" width="500" align="center">


<img src="https://github.com/Josbaney/ROBOTICS-AND-MECHATRONICS/blob/master/ELECTRONICA/HARDWARE/COMPONENTES/IMAGES/ArduinoISP_ATmegaBreadBoard.jpg" 
width="300" align="center">
# **VIDEO**

[![Click to see the youtube video](https://github.com/Josbaney/ROBOTICS-AND-MECHATRONICS/blob/master/ELECTRONICA/HARDWARE/COMPONENTES/IMAGES/NanoBot.jpg)](https://www.youtube.com/watch?v=BzUHAYvVQl0)

:octocat: 