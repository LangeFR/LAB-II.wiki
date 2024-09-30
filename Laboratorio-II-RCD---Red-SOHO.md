# Miembros del equipo
* Juan David Cetina Gómez
* Mateo de Jesús Vanegas Correa
* Sebastián Sánchez Sandoval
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

### Arquitecturas y Servicios
* DHCP
El servicio DHCP fue implementado para asignar automáticamente direcciones IP a los dispositivos de la red interna. Esta configuración permitió simplificar la administración de la red al evitar la asignación manual de direcciones IP a cada dispositivo, minimizando errores de configuración y facilitando la escalabilidad de la red.
![image](https://github.com/user-attachments/assets/a3168f48-0825-4b2b-ad4e-4c9808899428)

* DNS
El servicio DNS fue implementado para traducir nombres de dominio a direcciones IP, facilitando la navegación y el acceso a recursos internos y externos. El uso de DNS permite a los usuarios conectarse a otros dispositivos o servicios dentro de la red usando nombres de dominio en lugar de memorizar direcciones IP numéricas.
![image](https://github.com/user-attachments/assets/ea6be217-f23e-40ad-8260-a78cb9c2c51d)

* NAT
El servicio NAT se utilizó para permitir que los dispositivos de la red privada pudieran acceder a recursos externos en Internet. NAT traduce las direcciones IP privadas de la red interna a una única dirección IP pública, facilitando la comunicación con el exterior y, al mismo tiempo, proporcionando una capa adicional de seguridad al ocultar las direcciones internas de la red.

El tipo de NAT que se configuró fue PAT para permitir que múltiples dispositivos dentro de la red compartan una única dirección IP pública, diferenciando las conexiones a través de números de puerto. PAT es crucial en redes SOHO, donde se tiene acceso limitado a direcciones IP públicas.
...

# Procedimiento

1. Desarrolle un esquema de direccionamiento IPv4 basado en los requerimientos de red

![image](https://github.com/user-attachments/assets/ca87c58c-cc90-4e12-8877-ffd0c56e7562)

2. Monte la topología de red propuesta (Figura 1) en el cableado estructurado de la Sala de Redes en CISCO Packet Tracer

![image](https://github.com/user-attachments/assets/6d84645a-3ecb-4e6b-8ced-79dfa70d25df)


3. y 4. Evalúe y configure los servicios de red requeridos para la asignación eficiente del esquema de direccionamiento desarrollado.

**Asignación dinámica y/o estática de direcciones IP:**

* Asignación dinámica: Se utilizó el servicio DHCP para la asignación dinámica de direcciones IP dentro de la red interna. Esto se implementó en todos los dispositivos finales, como PCs, impresoras y otros dispositivos de usuario. La asignación dinámica permite que los dispositivos obtengan automáticamente una IP sin necesidad de configurarla manualmente, esto facilita la gestión en redes con un alto número de equipos.

**Traducción de Direcciones:**

*Traducción por puertos (PAT): Para maximizar el uso de la única dirección IP pública disponible, se configuró el servicio PAT (Port Address Translation), que es un tipo específico de NAT. PAT permite que múltiples dispositivos internos compartan la misma dirección IP pública mediante la asignación de diferentes números de puerto para cada conexión saliente. Este método es esencial para redes SOHO donde el acceso a direcciones IP públicas es limitado.

**Terminales donde se deben configurar los servicios:**

* Servidor DHCP: Este servicio se configuró en el servidor DCHP de la red SOHO, que asigna direcciones dinámicas a todos los dispositivos finales de la red.
* PAT: Este servicio fue configurado en el router principal de la red SOHO (R_SOHO) ya que este dispositivo es el encargado de gestionar la comunicación entre la red interna y la red externa (Internet).
* Servidor DNS: Este servicio se configuró en el extremo opuesto, donde se almacena la información sobre los servidores que deben utilizar el protocolo y las direcciones IP correspondientes. El servidor DNS es responsable de resolver nombres de dominio a direcciones IP, facilitando así la comunicación entre dispositivos en la red

5. Realice la asignación eficiente del esquema de direccionamiento desarrollado (tabla de direccionamiento). Verifique que se haya asignado correctamente las direcciones IP a cada uno de las interfaces de red de nodos terminales e intermedios. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.

**Nodos Terminales: **

`PC: ip config`

![image](https://github.com/user-attachments/assets/f72189a7-b851-4a0a-9c26-5bade7a7ce09)

**Nodos Intermedios:**

`Router> show ip interface brief`

![image](https://github.com/user-attachments/assets/498d9fee-c6a4-4a67-bb4c-2444cc298bfd)


6.y 7. Verifique que se hayan creado y configurado correctamente las VLANs. ¿Qué comando CISCO debe utilizar? Capture la verificación realizada.

`Switch> show vlan brief`

![image](https://github.com/user-attachments/assets/0f9e2cf4-58d0-4007-9a09-3bcfe19701d0)

8. Verifique que haya conectividad entre las PCs y dispositivos móviles pertenecientes a la misma VLAN.
* ¿Qué comandos TCP/IP debe utilizar?

`PC: ping [dispositivo/puerta]`

Ping ejectuado en el PC1 llamando al PC3

![image](https://github.com/user-attachments/assets/7ce78936-2d75-401f-987c-4931f6ee4658)

* ¿Los PCs y dispositivos móviles tienen conectividad con su puerta de enlace? ¿Por qué?

Los PCs y dispositivos móviles tienen conectividad con su puerta de enlace porque la configuración correcta del enrutamiento inter-VLAN y las direcciones IP asignadas permiten que el tráfico local se dirija a la puerta de enlace, que actúa como intermediaria entre diferentes redes o subredes.

* ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué?

Sí, existe conectividad entre PCs pertenecientes a VLANs distintas porque el enrutamiento inter-VLAN está correctamente configurado, lo que permite que los dispositivos de diferentes VLANs se comuniquen a través del router

Ping ejectuado en el PC1 llamando al Server-PT

![image](https://github.com/user-attachments/assets/1c7835cd-cc98-4b6e-8d83-a926e65084cc)

9. Si en el punto 8 encuentra problema(s) de conectividad, proponga y configure una solución al problema(s) identificado(s). Realice nuevamente las pruebas de conectividad para verificar su configuración. Capture la verificación realizada.

No se encontraron problemas al establecer la conectividad entre las diferentes VLANs, gracias a que los puertos de los routers estaban configurados como truncados, lo que permite el paso de todas las VLANs. Además, el router tenía registrada la información de todas estas VLANs, lo que facilitó la comunicación entre ellas.

10. Verifique que el protocolo STP esté configurado.

* ¿Qué comando CISCO debe utilizar?

`Switch> show spanning-tree`

![image](https://github.com/user-attachments/assets/757f5976-4e9f-413c-81bb-33b136a5b86f)


* ¿Cuál Switch fue asignado como puente raíz? ¿Por qué? 

![image](https://github.com/user-attachments/assets/26fe6953-0c03-46cf-89a8-cb1412c4e8ae)

El switch 2 fue escogido como puente raiz, este fue el seleccionado por tener la menor direccion MAC


11. Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router R_SOHO. ¿Qué comando TCP/IP debe utilizar?

`Router# telnet [Direccion IP]`

![image](https://github.com/user-attachments/assets/5bba5106-4044-4770-b7a4-57a01097f22d)

12. Evalúe y configure el protocolo de enrutamiento en las interfaces de red que se requieran. Anexe la evidencias de configuración.

![image](https://github.com/user-attachments/assets/7697b0a0-0b8f-4d25-ae94-40c545c8191f)

13. Todos los usuarios de la red SOHO deben tener acceso a la página web personalizada alojada en el Servidor Web. 

Se realizó la configuración del servidor DNS, configurando la página web personalizada con la URL www.jms.net, el acceso desde los PC's de las diferntes VLAN's requeria el enrutamiento de los routers INTERNET, enrutamiento que a pesar de ser intentado no se logró realizar, por lo que en vista de este problema, se adjuntan las evidencias de la configuración de la página web personalizada junto al código HTML utilizado en el servidor y su resultado previsto en la web.

![image](https://github.com/user-attachments/assets/3f26c8c2-5d28-4c03-9f4b-a8c465a6718f)
![image](https://github.com/user-attachments/assets/63f6da10-7c20-4960-86e1-79be75ce73a6)
![image](https://github.com/user-attachments/assets/0e544281-f0c2-4452-9505-bb53a24fb427)

14. Si requiere algún servicio adicional para el funcionamiento correcto de la red SOHO, presente y justifique el servicio requerido. 

No se requirio utilizar algun servicio adicional.

15. Documente las configuraciones de los routers y switches en un archivo .txt (Hint. Exportar show runningconfig).

[SW1.txt](https://github.com/user-attachments/files/17183267/SW1.txt)

[Router 4.txt](https://github.com/user-attachments/files/17183270/router4.txt)

[SW3.txt](https://github.com/user-attachments/files/17183271/SW3.txt)

[SW2.txt](https://github.com/user-attachments/files/17183272/SW2.txt)


----------------------------------------------
# Desafios y Soluciones

* Configuración del Controlador de LAN Inalámbrica (WLC):

Descripción: Se presentaron dificultades en la configuración del WLC, el cual no estaba asignado a una VLAN y su dirección IP no era accesible para las estaciones de trabajo.

Resolución Propuesta: Se recomendó modificar la dirección IP del WLC para que correspondiera a una VLAN accesible, o bien asignarlo adecuadamente desde el switch.

* Asignación de VLANs y Direcciones IP:

Descripción: Hubo confusión respecto a la asignación de identificadores de VLAN y direcciones IP durante la configuración.

Resolución Propuesta: Se aclaró que las direcciones IP estaban correctamente configuradas, y se revisaron las asignaciones para garantizar que cada dispositivo estuviera en la VLAN apropiada.

* Configuración del Sistema de Nombres de Dominio (DNS):

Descripción: Se identificó un problema con la configuración del sistema de nombres de dominio (DNS), lo que afectó negativamente la conectividad de la red.

Resolución Propuesta: Se estableció la necesidad de implementar el DNS como una medida esencial para restaurar la funcionalidad de la red.

# Conclusiones

La implementación de la red SOHO permitió reforzar conocimientos clave sobre la configuración y gestión de redes locales, así como su interconexión con redes externas. Se lograron configurar de manera exitosa servicios esenciales como DHCP, DNS y HTTP, fundamentales para la correcta operación de la red. En particular, la implementación de DHCP facilitó significativamente la asignación y administración automática de direcciones IP, optimizando la gestión de los dispositivos conectados.

Asimismo, se integraron múltiples tecnologías de manera efectiva, destacando la utilización de enrutamiento dinámico mediante distintos protocolos. Esto permitió asegurar una comunicación eficiente entre diferentes segmentos de la red, favoreciendo la escalabilidad y robustez de la infraestructura.

Además, se estableció con éxito la conexión de la red de área local (LAN) con Internet dentro de un entorno empresarial, logrando una integración fluida. Entre los principales desafíos abordados se encuentra la configuración y gestión de controladores inalámbricos (WLC), aspecto clave para el despliegue de la red.

Por último, se realizó una configuración adecuada de VLANs para segmentar el tráfico de la red, lo que, en conjunto con los servicios DHCP, DNS y HTTP, resultó en una red funcional y optimizada para facilitar la comunicación y colaboración entre los dispositivos conectados.

# Referencias

[1] Juan Manuel Aranda Lopez King, "Basic configuration. Slides". Available: https://www.onenote.com/ [Accessed: 1-Sep-2024]

[2] Cisco Networking Academy, "Networking Courses," [Online]. Available: https://www.netacad.com/courses/networking. [Accessed: 1-Sep-2024].

[3] eclassvirtual, "Wireless LAN Controller y Lightweight Access Point," YouTube, 11-Aug-2019. [Online]. Available: https://www.youtube.com/watch?v=RQeCZtRqhT0&t=333s&ab_channel=eclassvirtual. [Accessed: 27-Sep-2024].

[4] El Profe García, "WEB & DNS Servidor con Cisco- Packet Tracer," YouTube, 30-Jan-2013. [Online]. Available: https://www.youtube.com/watch?v=JTAvQQ5PPmk&t=182s&ab_channel=ElprofeGarc%C3%ADa. [Accessed: 24-Sep-2024].

[5] Wicca Genesis, "Configuración de una red con múltiples VLAN y servicio DHCP en un mismo servidor - Packet Tracer," YouTube, 15-Mar-2021. [Online]. Available: https://www.youtube.com/watch?v=Ekr0vXDnlrM&list=LL&index=8&ab_channel=WiccaGenesis. [Accessed: 25-Sep-2024].

