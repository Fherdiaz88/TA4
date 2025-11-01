Práctica 4 – Contenedores Docker: MySQL y phpMyAdmin
1. Titulo
Red de contenedores mysql y phpmyadmin

2. Tiempo de duración
Tiempo utilizado: 50 minutos

3. Fundamentos:
Docker es una plataforma que permite ejecutar aplicaciones en contenedores, los cuales son entornos ligeros y aislados. Cada contenedor incluye su propio sistema de archivos, librerías y configuraciones necesarias para ejecutar un servicio. En esta práctica se utilizan dos contenedores: MySQL (servidor de bases de datos relacional) y phpMyAdmin (interfaz web para administrar MySQL). Ambos se comunican mediante una red personalizada creada en Docker.

El concepto principal es la virtualización a nivel de sistema operativo. A diferencia de las máquinas virtuales, los contenedores comparten el mismo núcleo del sistema operativo, lo que los hace más rápidos y eficientes. En Docker, las imágenes son plantillas de solo lectura usadas para crear contenedores, mientras que los volúmenes permiten almacenar datos de forma persistente incluso cuando los contenedores son eliminados.

Durante la práctica, se emplearon los comandos:
- `docker network create`: para crear una red personalizada.
- `docker run`: para crear y ejecutar contenedores.
- `docker ps`: para verificar los contenedores activos.


4. Conocimientos previos.

Para realizar esta práctica, debemos tener claro los siguientes temas:
- Conocimientos básicos de comandos Linux o CMD.
- Fundamentos de bases de datos relacionales.
- Comprensión de conceptos de red y puertos.
- Habilidad para usar navegadores web y entornos de desarrollo.

5. Objetivos a alcanzar
- Implementar contenedores con MySQL y phpMyAdmin.
- Configurar una red personalizada en Docker.
- Establecer la comunicación entre ambos servicios.
- Crear una base de datos de prueba y administrarla gráficamente.

6. Equipo necesario:
- Computador con sistema operativo Windows 10/11.
- Docker Desktop versión 27.x o superior.
- Conexión a internet.
- Navegador web (Google Chrome o Microsoft Edge).


7. Material de apoyo.
- Documentación oficial de Docker: https://docs.docker.com/
- Documentación de phpMyAdmin: https://www.phpmyadmin.net/docs/
- Guía de la asignatura de Servidores Web.
- Cheatsheet de comandos Docker.

8. Procedimiento

-Paso 1: Crear una red personalizada para conectar los contenedores.
<img src="img/dok.jpg" width="800px" />

-Paso 2: Crear el contenedor MySQL con las variables de entorno necesarias.
<img src="img/dok2.jpg" width="800px" />


-Paso 3: Crear el contenedor phpMyAdmin y conectarlo a MySQL.
<img src="img/dok3.jpg" width="800px" />


Paso 4: Verificar que ambos contenedores estén corriendo.
<img src="img/dok4.jpg" width="800px" />


-Paso 5: Acceder a phpMyAdmin desde el navegador y crear la base de datos `test_docker` con la tabla `usuarios`.
<img src="img/dok5.jpg" width="800px" />

<img src="img/dok6.jpg" width="800px" />


9. Resultados esperados:

Al finalizar la práctica, se logró la creación de dos contenedores conectados por una red personalizada. El contenedor phpMyAdmin se comunicó exitosamente con MySQL, permitiendo crear una base de datos de prueba llamada `test_docker` y su tabla `usuarios`. Las capturas de pantalla demuestran el correcto funcionamiento de ambos servicios.


10. Bibliografía
Docker Inc. (2024). Docker Documentation. https://docs.docker.com/
phpMyAdmin Team. (2024). phpMyAdmin Documentation. https://www.phpmyadmin.net/docs/
Merkel, D. (2014). Docker: lightweight Linux containers for consistent development and deployment. Linux Journal, (239).
