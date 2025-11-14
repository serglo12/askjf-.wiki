Durante este sprint, nos hemos centrado en avanzar de forma significativa en el desarrollo del sistema multijugador de la plataforma. El trabajo realizado ha permitido dar un salto considerable en complejidad técnica, integrando comunicación en tiempo real, salas de espera dinámicas, sincronización simultánea de acciones y herramientas administrativas para la gestión interna del sistema.  
Además, se ha trabajado en la mejora visual y estructural de la interfaz, la reorganización del código para hacerlo más modular, la documentación técnica y la creación de pruebas unitarias que aumentan la estabilidad del proyecto.  
Estos avances fortalecen la plataforma y la acercan hacia su visión final de convertirse en un sistema de juegos totalmente funcional y coherente, capaz de gestionar múltiples usuarios interactuando de forma simultánea.

---

### Aportaciones del equipo

**Román** ha desempeñado un papel esencial en el desarrollo del núcleo técnico del sistema multijugador. Su trabajo ha comenzado por la creación de las salas de espera, permitiendo que los jugadores puedan agruparse, esperar rivales y coordinar sus partidas. Este componente ha requerido diseñar rutas específicas, gestionar el estado de las salas y estudiar diferentes librerías para manejar comunicación en tiempo real. 
Además, ha implementado la base del sistema de chat dentro de las salas, permitiendo enviar y recibir mensajes entre jugadores y coordinando acciones simultáneas como apuestas, movimientos y resultados, y todo lo mencionado lo utilizó para hacer el Coinflip multijugador, y conseguir finalmente el primer juego en este modo.
Esto ha sido la base para que los demás integrantes del proyecto sean capaces de comenzar a desarrollar sus respectivos juegos en modo multijugador. 
También se ha encargado del desarrollo del panel de administrador, añadiendo funciones avanzadas como visualizar información interna de los usuarios, editar sus datos o eliminarlos del sistema.  
Por último, ha gestionado el despliegue en PythonAnywhere, un proceso especialmente complejo este sprint debido a inconsistencias en dependencias, versiones y librerías necesarias para el multijugador, resolviendo todos los problemas hasta completar la instalación.

---

**Jesús** ha trabajado en la mejora estructural, visual y funcional de la plataforma, realizando un trabajo profundo sobre la interfaz y la organización de los archivos del proyecto.  
Ha rediseñado completamente las páginas de inicio de sesión y registro, modernizando su aspecto y facilitando la interacción del usuario. También ha reestructurado el Dashboard para integrar en él las nuevas salas multijugador, consiguiendo una entrada más ordenada y coherente para los juegos.  
Además, ha integrado el panel de administrador dentro del perfil de superusuario, logrando que las herramientas administrativas sean accesibles desde un único punto del sistema. Ha actualizado sus estilos para que encajen perfectamente con el resto de la web, mejorando la uniformidad visual del proyecto.  
Ha añadido el logo a la página principal, implementado las páginas de Política de Privacidad y Términos de Uso y mostrado enlaces hacia ellas en la página de registro. Asimismo, ha trabajado en la actualización de los textos legales.  
En cuanto a la estructura del proyecto, ha separado elementos comunes de las plantillas HTML para lograr una mayor modularidad y ha reorganizado endpoints y templates para aportar claridad y orden al backend, haciendo el sistema más mantenible y escalable.

---

**Clara** ha comenzado la implementación del modo multijugador del juego Carreras de Caballos. Su trabajo ha consistido en adaptar la lógica existente del juego individual para integrarla con el sistema de salas, sentando las bases necesarias para que varios jugadores puedan apostar en una misma carrera y ver los resultados de forma sincronizada. A pesar de no haber sido terminado completamente debido a su dificultad, se ha conseguido sentar la base del mismo. 

---

**Sergio** ha desarrollado la versión multijugador de la Ruleta. Esto ha implicado la sincronización de apuestas entre jugadores, la gestión del chat dentro de cada sala, la coordinación de la animación de la bola en tiempo real y la actualización simultánea de resultados y saldos.  
Además, ha desarrollado varios tests unitarios para garantizar la estabilidad del backend y la integridad del comportamiento de las funcionalidades principales
A nivel de GitHub, ha elaborado la Revisión Técnica Formal (RTF) de las historias de usuario del grupo Scrabble, contribuyendo al rigor metodológico del proyecto y apoyando el trabajo de otros equipos.

---

**Joan** ha sido el responsable de implementar el modo multijugador del Blackjack. Su aportación ha incluido diseñar la sincronización de cartas, turnos, decisiones de los jugadores y comportamiento del crupier en tiempo real, asegurando que todos los usuarios vean el mismo estado en cada momento.  
También ha garantizado que el saldo se actualice de forma coherente entre jugadores y que las mecánicas visuales respondan correctamente en cada round de la partida, además de integrarlo en las salas y conseguir crear el chat dentro de la página específica del Blackjack.
En la parte documental, ha realizado la RTF de la revisión, retrospectiva y planificación de los sprints del proyecto Veneris, contribuyendo a mantener un estándar técnico adecuado en la documentación entregada.

---

**Pablo** ha trabajado en la de GitHub del proyecto, elaborando la Revisión Técnica Formal de la gestión de riesgos del proyecto Feudalia. Su trabajo ha aportado una revisión crítica y detallada del riesgo tecnológico, operativo y organizativo, reforzando la parte metodológica del proyecto global. Además ha realizado algunas pruebas unitarias, en este caso a nivel de código.

---

**Fernando** ha realizado la revisión y retrospectiva de este Sprint III, analizando el rendimiento del equipo, estudiando los avances logrados, identificando puntos fuertes y aspectos a mejorar, lo que contribuye a mantener la organización del proyecto y a reforzar la transparencia del proceso de desarrollo.

---

Durante este sprint, como ya se han mencionado varias veces, hemos conseguido implementar por fin el modo multijugador a nuestro proyecto, y, tras muchos intentos fallidos en servidores locales, hemos logrado que funcione el proyecto unificado, el cual es visible actualmente en nuestra página web https://logbait.pythonanywhere.com/ . A pesar de ser un gran avance que nos lleva casi al final de nuestro proyecto, quedan juegos y funcionalidades por implementar, como puede ser el juego del póker y el multijugador definitivo de Carrera de Caballos. Estas tareas que han quedado pendientes, serán prioridad en el siguiente sprint. 

Teniendo en cuenta que decidimos posponer el único juego restante(póker) al sprint IV, hemos logrado acabar todas las tareas que nos habíamos planteado para este sprint, incluyendo la RTF de los distintos grupos.

Son evidentes las mejoras en la capacidad de adaptación y organización, logrando uno de los sprints más completos y complejos del proyecto hasta ahora.