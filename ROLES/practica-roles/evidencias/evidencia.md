Respuesta a preguntas de reflexión:

¿Qué diferencia hay entre la política de confianza y la política de permisos? ¿Qué pasaría si el rol tuviera solo una de las dos?
R/ La política de confianza define quién puede asumir el rol, mientras que la política de permisos define qué acciones puede realizar quien asuma el rol. Si el rol tuviera solo una de las dos, no podría cumplir su propósito.

¿Por qué es más seguro que la instancia use un rol en vez de guardar una llave de acceso con aws configure?
R/ Es mas seguro porque no se exponen credenciales de acceso y el rol se asigna automaticamente a la instancia EC2.

Con la política leer-reportes, ¿la instancia podrá listar el contenido del bucket? ¿Y borrar reporte.txt? Explica por qué.
R/ No, la política solo permite listar el contenido del bucket, no borrar archivos.

En el error del paso 20, ¿qué le falta por hacer antes de poder borrar el rol?
R/ Desasociar el rol de la instancia EC2.

Si mañana la instancia también necesita subir archivos al bucket, ¿qué cambiarías y en cuál de los dos archivos?
R/ Se debe modificar la política de permisos para permitir acciones de escritura, como s3:PutObject y s3:DeleteObject.