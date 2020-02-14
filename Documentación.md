# Welcome to the Edge_Computing wiki!
# Bienvenido a la wiki de Edge Computing

## Paper
* [A wearable sensor-based activity prediction system to facilitate edge computing in smart healthcare system](https://www.sciencedirect.com/science/article/abs/pii/S0743731518306270)
* [Real-Time Signal Quality-Aware ECG Telemetry System for IoT-Based Health Care Monitoring](https://ieeexplore.ieee.org/abstract/document/7857776)
* [Wireless Heart Rate Monitoring System using MQTT ](https://core.ac.uk/download/pdf/82790774.pdf)
* [Edge cognitive computing based smart healthcare system](https://www.sciencedirect.com/science/article/pii/S0167739X17326766)
* [Edge Computing for Smart Health: Context-Aware Approaches, Opportunities, and Challenges](https://ieeexplore.ieee.org/abstract/document/8674240)

***

### Aspectos relevantes

Actualmente las enfermedades cardiacas son una de las causas más recurrentes de
muerte alrededor del mundo, para prevenir que una enfermedad cardiaca llegue a
desarrollarse totalmente y llegue a tener la capacidad de ser mortal los diagnósticos
preventivos llegan a ser muy relevantes, una de las mejores técnicas de
diagnóstico son los electrocardiogramas (ecg), esta técnica se basa en medir las
señales eléctricas de los músculos cardíacos para detectar anomalías en el
funcionamiento del corazón, sin embargo, los dispositivos capaces de realizar
mediciones de estas señales se encuentran disponibles en pocos hospitales, debido
en parte a su costo, lo que implica que un paciente con antecedentes de
enfermedades cardiacas debe acudir a un hospital para conocer su condición actual, esto en parte hace que el tratamiento de enfermedades cardiacas sea más
complicado y dispendioso para los pacientes, además en casos de ciudades con
sobrepoblación como en nueva Delhi en India incluso contando con los dispositivos
no se cuenta con el personal médico para supervisarlos, por esto es importante
desarrollar dispositivos personales y accesibles que sean capaces de realizar pruebas
de ecg además de diagnósticos y notificaciones oportunas para que el personal
médico pueda atender a los pacientes más críticos. En los diferentes prototipos mostrados en la documentación el módulo AD8232 es
usado para capturar las lecturas del electrocardiograma, para el procesamiento el
módulo es conectado a microcontroladores como arduino o raspberry, incluso hay
prototipos que envían la información de varios AD8232 al microcontrolador a través
de bluethoot o suben la información a la nube con módulos wifi, algo que es
importante tomar en cuenta es que el módulo AD8232 toma las señales de manera
análoga, por lo que no hay pérdida de datos al tomar las mediciones de las señal de
ecg, sin embargo al digitalizar las señales para ser procesadas hay pérdidas de
información, pero esta se logra reducir a solo el 1% usando ciertas bibliotecas para la
digitalización de la señal, otro problema que se afronta es la filtración del ruido al
capturar la señal de ecg, para esto se proponen hasta 6 formas de filtrado de ruido.



El paper hacce uso de un modulo ESP8266 WI-FI en un microcontrolador Arduino y el protocolo MQTT, enfocado en comunicaciones livianas. La idea del paper es construir un prototupo simple de un sensor inalambrico para la monitorizacion cardiaca. El sistema incluye 4 partes, el sensor ccardiaco, un microcontrolador con el modulo ESP8266 Wi-Fi, MQTT en la raspberry pi y software de monitoreo. Los sensores se conectan a la raspberry pi, qué hace de MQTT broker, y este envia la infromacion a un cliente MQTT qué es el software de monitoreo. Tambien hace una breve explicacion de las diferencias entre el protocolo HTTP y el MQTT, demostrando qué el ultimo es una opcion más confiable en situaciones donde la velocidad de transmision es clave. Ademas de esto, es facilmente escalable a los nodos sensores y tiene muy poca carga de codigo en los , algo crucial cuando hay ancho de banda limitado.
Usan el software de broker MQTT Mosquitto, qué es open source y un cliente de software desarrollado en Node.js para la evaluacion inicial de los pacientes. Finalmente realizan pruebas de error de los datos obtenidos segun los sensores y manualmente, determinando errores de 2% a 6, incrementadose con la distancia entre sensores y el router usado.

## Arquitectura 

## Guias de uso
* [AD8232 Heart Rate Monitor Hookup Guide](https://learn.sparkfun.com/tutorials/ad8232-heart-rate-monitor-hookup-guide/all)


