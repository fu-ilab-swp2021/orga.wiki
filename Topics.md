**Please, choose at least one topic.**

# Topics

## \<Your Topic\>

\<brief description\>

**Interested**
* \<your name\>


## Katastrophenschutz-Versorgungsplatzsystem (https://github.com/fu-ilab-swp2021/SWP_IoT_MANVnet/)


Dieses Projekt könnte in Zusammenarbeit mit der Katastrophenschutz-Einheit der Johanniter-Unfall-Hilfe ein System entstehen lassen, das in Zukunft für tatsächliche Einsätze verwendet werden würde. Die Katastrophenschutz-Einheit der Johanniter-Unfall-Hilfe wird bei größeren Einsatzlagen dazugerufen, um die Feuerwehr bei der Behandlung von Patienten zu unterstützen. Die muss nicht umbedingt eine Einsatzlage mit Schwerverletzten sein, sondern kann auch wie bei dem Stromausfall in Neuköln der Fall sein. Dazu wird ein sogenannter Versorgungsplatz eingerichtet, welcher wiederum aus einem Sortierzelt, drei Behandlungszelten und einem Einsatzleitwagen besteht. Patienten werden im Sortierzelt aufgenommen und kategorisiert. Anschließend werden sie einem Behandlungszelt zugewiesen und dorthin begleitet. Alle Informationen bezüglich welche Personen behandelt werden, welche Maßnahmen ergriffen werden müssen und wie viele Behandlungsplätze belegt sind, müssen im Einsatzleitwagen zusammengetragen werden. Zudem sollten Behandlungszelte vorab informiert werden, wenn gleich ein Patient vom Sortierzelt eintrifft. Bislang werden diese Informationen über physikalische Zettel ausgetauscht, die ein Läufer zwischen den Standorten hin und her reicht. Dieses Projekt zielt darauf ab, eine digitale Alternative dazu zu konzipieren und anschließend mit der Umsetzung zu beginnen. 

<details>
  <summary>Weitere Details bezüglich der Umsetzung</summary>
	Der Plan wäre, dass eine gecachte Webseite auf einem Mobiltelefon angezeigt wird und über den Mirkophonausgang mit einem IoTDevice (zum Beispiel einem UWB-Sender) kommuniziert. Der UWB-Sender würde  die Daten an in der Umgebung befindliche RaspberryPi's übertragen, die ebenfalls mit einem UWB-Modul ausgestattet sind. Die RaspberryPi's könnten dann im Behandlungszelt und im Einsatzleitwagen auf großen Monitoren eine übersichtliche Darstellung der Informationen ermöglichen. Weitere Vorschläge für andere Umsetzungen sind aber gern gesehen. Bei der Übertragung ist der Datenschutz von den Informationen ein ganz wichtiger Punkt, der zuberücksichtigen ist. Ein sehr umfassendes Thema also, das aber sehr viele Bereich abdeckt und von großem Nutzen sein könnte.
</details>

**Interested**
* Justus Purat
* Karl Skomski
* Corin Baurmann
* Tim Kluge
* Jonas Weber

## Corona Warn-App Scanner
This project designs and implements a scanner that explores the deployment of the Corona Warn-App based on a privacy-friendly IoT device. Part of this project is a scanner running RIOT and a web server that collects and presents the results of one or multiple scanners. The results should show how many Warn-Apps have been measured with respect to time and location. You may also want to measure approximative distances between the apps. In addition to a detailed presentation of results on a web page, you may also want to think about immediate visualization options of results to the user of the scanner. Furthermore, in case of multiple scanners in vicinity, the scanners should be able to exchange the measured data.

**Interested**
* Fabrizio Kuruc
* Wael Amayri
* Alexander Gröttrup
* Emil Merle
* Justus Purat
* Lino Steinhau
* Cedric Ressler


## LoRa Scanner
This project implements a LoRa scanner, i.e., a passive packet sniffer, based on a low-end IoT device running RIOT. You basically conduct a reproducibility study of [https://doi.org/10.1145/3431832.3431835](https://doi.org/10.1145/3431832.3431835) but on a different class of hardware to make monitoring cheap and easy. The collected results should be made available via a web page. Furthermore, in case of multiple scanners in vicinity, the scanners should be able to exchange the measured data.

**Interested**
* Alexander Gröttrup
* Emil Merle
* Cedric Ressler
* Jakob Bork

## Watering System

Build a watering system for plants. The idea is to have a sensor for humidity and temperature in the ground near the plants. Additionally, you could use weather data for information gathering. You could use this information, so you know when to water the plants. In this case, you could activate a water pump to water the plants. Results should be presented on a web site in near real-time.

**Interested**
* Fabrizio Kuruc
* David Morales Chinchilla
* Lilly Guo
* Lino Steinhau
* Eleftheria Papageorgiou
* Gabriela Villamarin


## Scalable processing of BGP data
BGP dumps are a cornerstone to monitor Internet backbone routing. In this project, you design and implement a highly scalable solution that is able to process offline dumps of all public route collectors in parallel. Based on your solution, you analyse real BGP data to gain a better understanding of the current Internet backbone routing. Your solution should extend `bgpreader`, which is part of [BGPStream](https://bgpstream.caida.org/). If you are interested in scalable data processing, this is your topic.

**Interested**
* Felix Sekul
* Sebastian Kulich
* David Morales Chinchilla
* Alexander Gröttrup
* Jakob Bork

## Monitoring the Resource Public Key Infrastructure (RPKI)

[RPKI MIRO](http://rpki-miro.realmv6.org/) is an open source framework to monitor the Resource Public Key Infrastructure. It is used by major companies such as AT&T and Google. The main objective is to give extensive but painless insight into the published RPKI content. A crucial component is the RPKI Browser. The current version of the RPKI Browser is very basic. In this software project, the RPKI Browser should be extended. This might include (1) extension to allow for different fetching strategies of the RPKI objects (rsync vs. rrdp), (2) better presentation of the distribution of RPKI objects per publication point, (3) assessment of the reliability of publication points, (4) improved statistics.

If you are interested in this topic, you will work on backend technologies or frontend aspects (JavaScript, webfrontends), and get a better understanding which information secures the current Internet backbone routing.

**Interested**
* Alexander Gröttrup
* Jakob Bork


## Predictive Maintenance with IoT devices
Attaching small IoT devices/sensors onto machines which measure vibration, temperature, etc. Something similar to this: [VibConnect Fraunhofer](https://www.lbf.fraunhofer.de/de/projekte-produkte/iot-sensor-technology-de.html). The idea in the project would be to combine the measurements of some sensors at a central unit (over the internet or locally) and for example visualize the data through a Web Interface. As it would be difficult to visit real production sites, the sensors could be attached at devices at home, for example the coffee machine while pouring a cup. Real world application aim in predicting the failure of a machine in a near future, e.g. based on some anomally in the measured data. This part would be out of scope. Happy for ideas/suggestions if this fits into this course and/or how to adjust the aim/scope of the project accordingly and if this seems affordable, as on a first glance some sensors are quite expensive. But maybe something similar can be constructed with other sensors. Basically the watering system project described above would be similiar to this one.

**Interested**
* Fabrizio Kuruc
* Lino Steinhau
* Eleftheria Papageorgiou


## Raumbasiertes Personen-Zähl-System
Coronabedingt ist es heutzutage wichtig, die Personenanzahl in Räumen zu beschränken und über die Anzahl von Personen in einem Raum Bescheid zu wissen, gegebenenfalls Überschreitungen der maximalen Anzahl bzw. maximalen Aufenthaltsdauer festzustellen und darüber zu informieren.
Ein festinstalliertes IoT-Gerät pro Raum nutzt verfügbare drahtlose Protokolle wie z.b. Bluetooth oder WLAN, um die Anzahl der Personen im Raum in Echtzeit zu erfassen. Die gesammelten Informationen sind über diverse Endgeräte abrufbar, z.B. über fest installierte Monitore. Personen könnten auch individuell über ihre mobilen Endgeräte benachrichtigt werden. Die festinstallierten IoT-Geräte kommunizieren über ein geeignetes Protokoll mit einer zentralen Instanz.

**Interested**
* Lino Steinhau
