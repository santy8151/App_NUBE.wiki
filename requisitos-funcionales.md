# requisitos funcionales

## gestión de usuarios:
* el sistema debe permitir el registro e inicio de sesión mediante correo y contraseña
* el programa debe diferenciar entre usuarios gratuitos y usuarios premium  
* los usuarios gratuitos deben recibir 10 tokens diarios para jugar  
* los usuarios premium deben tener acceso ilimitado y sin anuncios  
* el sistema debe almacenar la información del usuario en una tabla hash que contenga nombre, tipo de cuenta, tokens y su historial de juego  

## integración de juegos (API GamePix):
* la plataforma debe permitir cargar juegos HTML5 mediante iframe embebido  
* el sistema debe integrar la API/SDK de GamePix para registrar eventos del juego (inicio, pausa, reinicio, resultados)  
* debe permitir obtener y mostrar los puntajes de los usuarios para gestionar torneos o competencias  
* los juegos deben ejecutarse completamente desde el navegador sin necesidad de descargas locales  

## sistema de colas de acceso:
* los usuarios gratuitos deben ser gestionados mediante una cola FIFO  
* los usuarios premium deben tener acceso inmediato mediante una cola de prioridad  
* el sistema debe mostrar mensajes informativos a los usuarios mientras esperan su turno  

## gestión de anuncios:
* el sistema debe mostrar anuncios a los usuarios gratuitos antes o durante el juego  
* los anuncios deben almacenarse en un árbol binario de búsqueda ordenado por prioridad  
* el sistema debe seleccionar el anuncio más relevante según su nivel de inversión o cantidad de visualizaciones  
* al mostrarse un anuncio, el sistema debe actualizar su posición en el árbol  

## gestión de torneos y puntajes:
* el sistema debe registrar y mostrar los puntajes obtenidos por cada jugador mediante la API de GamePix  
* debe existir una sección donde se muestren los resultados y el ranking de los torneos  
* el sistema debe permitir crear torneos semanales o mensuales  
* los administradores deben poder reiniciar o modificar las reglas de los torneos  

## sistema de suscripciones y monetización:
* debe permitir que los usuarios actualicen su cuenta a premium mediante un método de pago  
* los anuncios deben generar ingresos según las impresiones y clics registrados  
* los administradores deben poder consultar reportes de ingresos por suscripción y publicidad  

## panel de administración:
* el administrador debe poder gestionar usuarios, juegos, anuncios y torneos  
* debe visualizar métricas sobre uso del sistema, cantidad de partidas y rendimiento  
* debe contar con herramientas para monitorear errores y reiniciar sesiones  

## compatibilidad y estabilidad del sistema:
* el sistema debe ser accesible desde navegadores modernos y dispositivos móviles  
* debe mantener una conexión estable con los servidores de GamePix  
* en caso de error en la carga del iframe, debe mostrarse un mensaje amigable indicando el fallo  
