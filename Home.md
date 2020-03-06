# Welcome to the Edge_Computing wiki!
# Bienvenido a la wiki de Edge Computing

## Documentation
## Documentos
* [A wearable sensor-based activity prediction system to facilitate edge computing in smart healthcare system](https://www.sciencedirect.com/science/article/abs/pii/S0743731518306270)
* [Real-Time Signal Quality-Aware ECG Telemetry System for IoT-Based Health Care Monitoring](https://ieeexplore.ieee.org/abstract/document/7857776)
* [Wireless Heart Rate Monitoring System using MQTT ](https://core.ac.uk/download/pdf/82790774.pdf)
* [Edge cognitive computing based smart healthcare system](https://www.sciencedirect.com/science/article/pii/S0167739X17326766)
* [Edge Computing for Smart Health: Context-Aware Approaches, Opportunities, and Challenges](https://ieeexplore.ieee.org/abstract/document/8674240)
* [Raspberry Pi as Internet of Things hardware:
Performances and Constraints](https://www.researchgate.net/profile/Vladimir_Vujovic/publication/280344140_ELI16_Maksimovic_Vujovic_Davidovic_Milosevic_Perisic/links/55b3368608ae9289a08594aa.pdf)
***
## Relevant aspects
Currently, heart disease is one of the most recurring causes of death around the world, to prevent a heart disease from fully developing and becoming capable of being fatal preventive diagnoses become very relevant, one of the best techniques from the electrocardiograms (ecg) are diagnostic, this technique is based on measuring the electrical signals of the heart muscles to detect abnormalities in the functioning of the heart, however, the devices capable of making measurements of these signals are available in few hospitals, because
partly at its cost, which implies that a patient with a history of heart disease should go to a hospital to know his current condition, this partly makes the treatment of heart disease more complicated and costly for patients, also in cases of cities with over-population as in new Delhi in India even with the devices there is no medical staff to supervise them, so it is important to develop personal and accessible devices that are capable of testing ECG in addition to timely diagnoses and notifications so that medical staff can attend to the most critical patients. In the different prototypes shown in the documentation the AD8232 module is used to capture the electrocardiogram readings, for processing the module is connected to micro-controllers such as arduino or raspberry, there are even prototypes that send the information of several AD8232 to the micro-controller via bluethoot or upload the information to the cloud with Wi-Fi modules, something that is important to take into account is that the AD8232 module takes the signals in an analogous way, so there is no data loss when taking the measurements of the signals ecg, however, by digitizing the signals to be processed there are losses of information, but this is reduced to only 1% using certain libraries for the digitization of the signal, another problem that is faced is the noise filtration when capturing the ecg signal, for this up to 6 forms of noise filtering are proposed.
One of the papers makes use of a module ESP8266 WI-FI in an Arduino microcontroller and the MQTT protocol, focused on light communications. The idea of ​​the paper is to build a simple prototype of a wireless sensor for cardiac monitoring. The system includes 4 parts, the ccardiac sensor, a microcontroller with the ESP8266 Wi-Fi module, MQTT on the raspberry pi and monitoring software. The sensors are connected to the raspberry pi, what makes MQTT broker, and this sends the information to an MQTT client what is the monitoring software. It also makes a brief explanation of the differences between the HTTP protocol and the MQTT, demonstrating that the latter is a more reliable option in situations where the transmission speed is key. In addition to this, it is easily scalable to the sensor nodes and has very little code load on them, something crucial when there is limited bandwidth.
They use the MQTT Mosquitto broker software, what is open source and a software client developed in Node.js for the initial evaluation of patients. Finally, they perform error tests of the data obtained according to the sensors and manually, determining errors from 2% to 6, increasing with the distance between sensors and the router used.


### Aspectos relevantes
Actualmente las enfermedades cardíacas son una de las causas más recurrentes de muerte alrededor del mundo, para prevenir que una enfermedad cardíaca llegue a desarrollarse totalmente y llegue a tener la capacidad de ser mortal los diagnósticos preventivos llegan a ser muy relevantes, una de las mejores técnicas de
diagnóstico son los electrocardiogramas (ecg), esta técnica se basa en medir las señales eléctricas de los músculos cardíacos para detectar anomalías en el funcionamiento del corazón, sin embargo, los dispositivos capaces de realizar mediciones de estas señales se encuentran disponibles en pocos hospitales, debido
en parte a su costo, lo que implica que un paciente con antecedentes de enfermedades cardíacas debe acudir a un hospital para conocer su condición actual, esto en parte hace que el tratamiento de enfermedades cardíacas sea más complicado y dispendioso para los pacientes, además en casos de ciudades con sobre-población como en nueva Delhi en India incluso contando con los dispositivos no se cuenta con el personal médico para supervisarlos, por esto es importante desarrollar dispositivos personales y accesibles que sean capaces de realizar pruebas
de ecg además de diagnósticos y notificaciones oportunas para que el personal médico pueda atender a los pacientes más críticos. En los diferentes prototipos mostrados en la documentación el módulo AD8232 es usado para capturar las lecturas del electrocardiograma, para el procesamiento el módulo es conectado a micro-controladores como arduino o raspberry, incluso hay prototipos que envían la información de varios AD8232 al micro-controlador a través de bluethoot o suben la información a la nube con módulos wifi, algo que es importante tomar en cuenta es que el módulo AD8232 toma las señales de manera análoga, por lo que no hay pérdida de datos al tomar las mediciones de las señal de ecg, sin embargo al digitalizar las señales para ser procesadas hay pérdidas de información, pero esta se logra reducir a solo el 1% usando ciertas bibliotecas para la
digitalización de la señal, otro problema que se afronta es la filtración del ruido al capturar la señal de ecg, para esto se proponen hasta 6 formas de filtrado de ruido.
Uno de los papers hace uso de un modulo ESP8266 WI-FI en un microcontrolador Arduino y el protocolo MQTT, enfocado en comunicaciones livianas. La idea del paper es construir un prototupo simple de un sensor inalambrico para la monitorizacion cardiaca. El sistema incluye 4 partes, el sensor ccardiaco, un microcontrolador con el modulo ESP8266 Wi-Fi, MQTT en la raspberry pi y software de monitoreo. Los sensores se conectan a la raspberry pi, qué hace de MQTT broker, y este envia la infromacion a un cliente MQTT qué es el software de monitoreo. Tambien hace una breve explicacion de las diferencias entre el protocolo HTTP y el MQTT, demostrando qué el ultimo es una opcion más confiable en situaciones donde la velocidad de transmision es clave. Ademas de esto, es facilmente escalable a los nodos sensores y tiene muy poca carga de codigo en los , algo crucial cuando hay ancho de banda limitado.
Usan el software de broker MQTT Mosquitto, qué es open source y un cliente de software desarrollado en Node.js para la evaluacion inicial de los pacientes. Finalmente realizan pruebas de error de los datos obtenidos segun los sensores y manualmente, determinando errores de 2% a 6, incrementadose con la distancia entre sensores y el router usado.
***
## Hardware:
### Raspberry pi:
Es una placa computadora de bajo coste desarrollada en el Reino Unido por la Fundación Raspberry pi, con el objetivo de estimular la enseñanza de la informática en las escuelas. La placa Raspberry Pi 3 modelo B es la tercera generación de Raspberry Pi
Especificaciones
CPU Quad Core 1.2GHz Broadcom BCM2837 de 64 bits
• 1 GB de RAM
• BCM43438 wireless LAN y Bluetooth Low Energy (BLE) a bordo
• GPIO extendido de 40 pines
• 4 puertos USB 2
• Salida estéreo de 4 polos y puerto de vídeo compuesto
• HDMI de tamaño completo
• Puerto de cámara CSI para conectar una cámara Raspberry Pi
• Puerto de pantalla DSI para conectar una pantalla táctil Raspberry Pi
• Puerto Micro SD para cargar su sistema operativo y almacenar datos
• Fuente de alimentación Micro USB conmutada mejorada hasta 2.5A

![](https://github.com/FelipeOlivaresM/Edge_Computing/blob/master/Images/rapsberry.jpg)
### Arduino:

Es una plataforma de computación física de código abierto basada en una placa de microcontrolador simple, y un entorno de desarrollo para software de escritura para la placa. Puede recibir información de una variedad de sensores y puede afectar su entorno controlando luces, motores y otros actuadores. El microcontrolador en la placa de hardware se puede programar utilizando el lenguaje de programación Arduino y el Arduino Integrated Development Environment (IDE). Arduino admite dos modos de trabajo, independiente o conectado a una computadora mediante un cable USB.

![](https://github.com/FelipeOlivaresM/Edge_Computing/blob/master/Images/arduino.jpg)

### Modulo ECG AD8232
El módulo AD8232 permite registrar la actividad eléctrica del corazón, es decir, obtener un electrocardiograma o ECG. El electrocardiograma (EKG o ECG) es una prueba diagnóstica no invasiva que evalúa el ritmo y la función cardiaca a través de un registro de la actividad eléctrica del corazón. Esta actividad eléctrica se puede recoger a través de unos electrodos colocados en la piel, específicamente en la parte anterior del pecho, en los brazos y piernas. este modulo esta integrado con amplificadores de señal y filtros de ruido especialmente calibrados para las señales ECG. El módulo suprime el ruido de 60Hz generado por la electricidad doméstica. La salida del módulo es de tipo analógico.

![](https://github.com/FelipeOlivaresM/Edge_Computing/blob/master/Images/ecg.jpg)

## Software:
### Arduino IDE:
Arduino IDE es un entorno de desarrollo y en él se realiza la programación de cada una de las placas de Arduino. Tiene como base el entorno de Processing al igual que un lenguaje de programación fundamentado en Wiring.

### Raspbian OS:
Raspbian es el sistema operativo recomendado para Raspberry Pi (al estar optimizado para su hardware) y se basa en una distribución de GNU/Linux llamada Debian.

***
## Architecture 

### General Solution
![](https://github.com/FelipeOlivaresM/Edge_Computing/blob/master/Images/Diagrama%20de%20bloques%20EoT.png)

### Particulary Solution
![](https://github.com/FelipeOlivaresM/Edge_Computing/blob/master/Images/diagrama%20de%20flujo%20EoT.png)

## Block Diagram
![](https://github.com/FelipeOlivaresM/Edge_Computing/blob/master/Images/Diagramadebloque.PNG)

### Conection Sensor to Arduino
![](https://github.com/FelipeOlivaresM/Edge_Computing/blob/master/Images/EstructuradeConexion.jpeg)

### Location of sensory elements for effective sampling.
![](https://github.com/FelipeOlivaresM/Edge_Computing/blob/master/Images/Diagramadelocalizacion.jpeg)




***

## User Guide
* [AD8232 Heart Rate Monitor Hookup Guide](https://learn.sparkfun.com/tutorials/ad8232-heart-rate-monitor-hookup-guide/all)
* [Gettin Started with Raspberry Pi](https://www.blackmagicboxes.com/wp-content/uploads/2016/12/makestartingpibook.pdf)



