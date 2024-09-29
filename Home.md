Laboratorio 1 RCD / Red - Interconexión

# Introducción

En este proyecto, se aborda el desafío de diseñar y configurar una red SOHO (Small Office/Home Office) eficiente, con el objetivo de proporcionar conectividad segura y de calidad para una pequeña oficina o un entorno doméstico con necesidades profesionales. Utilizando Cisco Packet Tracer, se ha desarrollado una red que garantiza el acceso seguro a los servicios de internet y la correcta segmentación de los dispositivos conectados mediante subneteo y direccionamiento IPv4.

El propósito de este proyecto es aplicar los conocimientos adquiridos en redes, incluyendo la configuración de dispositivos de red, la elección de topologías adecuadas, y la implementación de servicios como DHCP y NAT. El objetivo es asegurar una experiencia de conexión fluida y sin interrupciones para todos los usuarios dentro del entorno SOHO, maximizando la eficiencia en el uso de los recursos de red.

Este documento detalla el proceso de desarrollo de la solución, que incluye la configuración de los elementos de red, la selección de la topología, y la implementación de servicios y protocolos esenciales como el subneteo, el direccionamiento IPv4, y el uso de servicios de red. Además, se incluyen las conclusiones y los desafíos encontrados durante el desarrollo del proyecto, así como recomendaciones para futuras mejoras en la red.


# Objetivos
## Objetivo General:

* Diseñar y configurar una red SOHO, aplicando los conceptos de subneteo, direccionamiento IPv4, servicios de red y topologías LAN, mediante la simulación en Cisco Packet Tracer.

## Objetivos Específicos:

* Comparar y evaluar diferentes diseños de redes SOHO y empresariales, destacando las diferencias en servicios, protocolos y equipos involucrados.
* Formular un esquema de direccionamiento IPv4 eficiente, aplicando las técnicas de subneteo para optimizar el uso de direcciones IP en la red.
* Configurar y simular una topología de red SOHO en Cisco Packet Tracer, asegurando la correcta operación de los servicios de red y la conectividad entre dispositivos.
* Analizar los resultados obtenidos de la simulación para identificar posibles mejoras en el rendimiento de la red y ajustar la configuración según los requerimientos específicos del proyecto.

# Miembros del equipo
* Juan David Cetina Gómez
* Mateo de Jesús Vanegas Correa
* Sebastián Sánchez Sandoval
# Configuracion de Red
## Descripcion de los dispositivos

### Cableado Estructurado

### Dispositivos finales:
* 1 Tablet
* 1 Smartphone
* 1 Laptop
* 4 PCs
* 2 Printers

### Dispositivos de red:
* 1 WLC
* 1 Light Weight Acess Point
* 5 Switches
* 4 Routers
* 3 Servidores

## Configuración de los Dispositivos y las Redes
## Direcciones IP:
![image](https://github.com/user-attachments/assets/ca87c58c-cc90-4e12-8877-ffd0c56e7562)

## Configuraciones clave

## Topologias de Red

### Arquitecturas y Servicios
* DHCP
El servicio DHCP fue implementado para asignar automáticamente direcciones IP a los dispositivos de la red interna. Esta configuración permitió simplificar la administración de la red al evitar la asignación manual de direcciones IP a cada dispositivo, minimizando errores de configuración y facilitando la escalabilidad de la red.
...
* DNS
El servicio DNS fue implementado para traducir nombres de dominio a direcciones IP, facilitando la navegación y el acceso a recursos internos y externos. El uso de DNS permite a los usuarios conectarse a otros dispositivos o servicios dentro de la red usando nombres de dominio en lugar de memorizar direcciones IP numéricas.
...
* NAT
El servicio NAT se utilizó para permitir que los dispositivos de la red privada pudieran acceder a recursos externos en Internet. NAT traduce las direcciones IP privadas de la red interna a una única dirección IP pública, facilitando la comunicación con el exterior y, al mismo tiempo, proporcionando una capa adicional de seguridad al ocultar las direcciones internas de la red.
...
* PAT
Ademas se configuró PAT para permitir que múltiples dispositivos dentro de la red compartan una única dirección IP pública, diferenciando las conexiones a través de números de puerto. PAT es crucial en redes SOHO, donde se tiene acceso limitado a direcciones IP públicas.
...

# Desafios y Soluciones

# Problemas encontrados
## Soluciones implementadas
## Conclusiones

# Referencias

