URL DE API FUNCIONANDO: 
http://54.167.29.14:8080/actuator/health


Respuesta a preguntas paso 6:
Detén la instancia, enciéndela de nuevo y compara la IP pública. ¿Cambió?
R/ Si, ya la Ip publica no es la misma

Vuelve a probar tu API con la IP nueva. ¿Responde sola?
R/ Si, me responde sola porque en el docker-compose.yml incluye el restart: unless-stopped.