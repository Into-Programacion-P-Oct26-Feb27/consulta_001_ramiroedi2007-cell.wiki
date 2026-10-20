Nombre: Edison Ramiro Puglla Quezada
# Pregunta 1. ¿Qué es la virtualización en informática?
Es la creacion de una sesion virtual y representa el paso definitivo del hardware rigido al software flexible, el cual no es simplementa "simular" una computadora si no es un proceso de abstraccion, empaquetamiento y redistribucion de recursos fisico mediante codigo, se usa un hipervisor (un control de software) para simular el hardare completo, cada máquina virtual incluye su propio sistema operativo completo, librerías y aplicaciones. Consumen más recursos y tardan más en arrancar. Ejemplos: 
1. VMware
2. VirtualBox
3. Hyper-V.

<img width="715" height="429" alt="image" src="https://github.com/user-attachments/assets/a8a6e593-bb43-4f08-8d53-3864908e0010" />


# Pregunta 2. ¿Qué es Docker y para qué sirve?
Es una plataforma de codigo abierto contenedorizacion (virtualizacion de un sistema operativo) srive para empaquetar una aplicación junto con todo lo que necesita para funcionar (código, librerías, configuraciones y dependencias) utiliza las características de aislamiento del núcleo del sistema operativo (como los namespaces y cgroups en Linux), por lo que no necesita levantar un sistema operativo entero por cada aplicación y sus ventajas son menor consumo de recursos al no duplicar el sistema operativo y tiene portabilidad y tiene un inicio rapido.

<img width="400" height="331" alt="image" src="https://github.com/user-attachments/assets/9e49ee8c-a03d-4129-bce2-5195f7538f55" />


# Pregunta 3. ¿Qué es un contenedor en Docker?
Es un software estandar que empaqueta el código de una aplicación y todas sus dependencias (librerías, herramientas del sistema y configuraciones) para que la aplicación se ejecute de forma rápida y confiable en cualquier entorno informático, para entenderlo es como una carga de un barco, tiene muchas caracteristicas como:
1. Aislamiento
2. Particionamiento
3. Encapsulacion
4. Independencia del hardware

<img width="650" height="517" alt="image" src="https://github.com/user-attachments/assets/ff27dd29-906f-47c8-8554-402a2260ae0b" />



# Pregunta 4. ¿En qué situaciones se utiliza Docker?
Se utiliza principalmente en para garantizar consistencia en entornos para garantizar consistencia entre entornos, optimizar el uso de recursos y acelerar el ciclo de vida del desarrollo de software.
Aqui detallo los escenarios especificos 
1. Arquitectura de microservicios 
2. Consistencia entre entornos (local, testing, Produccion)
3. Integracion y Despliegue continuo (CI/CD)
4. Pruebas rapidas de herramientas y base de datos 
5. Escalado bajo demanda y alta disponibilidad 
6. Aislamiento y seguridad de Aplicaciones

<img width="800" height="904" alt="image" src="https://github.com/user-attachments/assets/4b04e043-3746-43d3-b17c-e90ff6e51750" />

Referencias:
* https://docs.docker.com/get-started/docker-overview/
* https://www.docker.com/resources/what-container/
* https://www.ibm.com/think/topics/virtualization
* https://www.oracle.com/virtualization/virtualization-explained/
* https://www.sysgo.com/technology/embedded-linux/virtualization