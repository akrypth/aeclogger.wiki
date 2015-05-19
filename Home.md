# Features

AECLogger is a programm written in C to control and log the photovoltaic microinverters-models from "AEConversion" formerly "Aptronic", which are equipped with HS485 or PLC (with HS485-gateway). The goal is to use one of those popular and cheap Linux-developer-boards like RaspberryPI / Cubiebords / Odroids, connected with the HS485-interface via USB-converters, to log in realtime the status information and control power-reduction of the inverters, via a simple web-Interface.
<p align="Center"><img src="https://cloud.githubusercontent.com/assets/11571481/7700283/e1ee2512-fe1d-11e4-8749-45461d8e21de.jpg" width="550"></p>
There are data-logger for those microinverters available in the market, but they have some disadvantages:
* expensive (> 500€)
* logging to external portals (currently there are people struggling with insolvent portal-providers)
* not using the full functionality (e.g. power-reduction)
* closed source - therefore hard to integrate into existing house-control-systems

I also could not find any open-source solutions, I guess this is because it´s a very special  product and the protocol to communicate with the inverters is not published. 
There is a Java-application available from AEConversion (called AESolar), this is the source of re-engineering this communication protocol, which is implemented in AECLogger.

The program is designed for small Linux-boards, with limited CPU und memory.  It has a small footprint and no special library dependencies - only standard C and zlib (web-data is transfered compressed for efficiency). The webserver is part of the Programm using JavaScript and HTML5 functionalities. The graphs are created using the non-commercial version of [Canvas.js](http://canvasjs.com/) - pure JavaScript. 

**The webinterface works only on current version of modern browers (HTML5) tested IE, Chrome, Firefox.**

Overview: 

<p align="Center"><img src="https://cloud.githubusercontent.com/assets/11571481/7700277/da0fbee6-fe1d-11e4-8ea3-30e79be9c69b.jpg" width="550"></p>

View per inverter: 

<p align="Center"><img src="https://cloud.githubusercontent.com/assets/11571481/7700283/e1ee2512-fe1d-11e4-8749-45461d8e21de.jpg" width="550"></p>

Detail / config-info per inverter: 

<p align="Center"><img src="https://cloud.githubusercontent.com/assets/11571481/7700292/ece1cdd4-fe1d-11e4-8b7d-1f581461a97a.jpg" width="550"></p>

Status / error page per inverter: 

<p align="Center"><img src="https://cloud.githubusercontent.com/assets/11571481/7700288/e8a4007a-fe1d-11e4-973c-33e7df00cfb2.jpg" width="550"></p>



Log-analysis / -export:

<p align="Center"><img src="https://cloud.githubusercontent.com/assets/11571481/7700294/f2309824-fe1d-11e4-8263-a9bb55939257.jpg" width="550"></p>

