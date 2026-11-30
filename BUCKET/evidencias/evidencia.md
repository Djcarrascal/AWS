Respuestas a preguntas de reflexión:
¿Por qué el nombre de tu bucket tuvo que ser distinto al de tus compañeros si cada uno tiene su propia cuenta?
R/ Porque los buckets tienen deben tener un nombre único a nivel global, no pueden haber 2 incluso en diferentes 
regiones.

El usuario del paso 21 pudo leer un archivo, pero en el paso 22 no pudo ver la lista. ¿Qué acción le faltaba en la política?
R/ Le faltaba la acción de s3:ListBucket.

En la política, ¿qué significa el /* al final del Resource? ¿Qué pasaría si se quitara?
R/ El "/*" significa que se permite el acceso a todos los archivos dentro del bucket. Si se quitara, no se permitiría el acceso a ningún archivo.

¿En qué se diferencia compartir un archivo con un enlace temporal de hacer público el bucket?
R/ Un enlace temporal solo da acceso a un archivo por un tiempo determinado, mientras que hacer público un bucket da acceso a todos los archivos del bucket de forma permanente.

Según el modelo de responsabilidad compartida, si alguien deja un bucket público con datos de clientes, ¿de quién es la responsabilidad?
R/ Es responsabilidad del cliente, ya que es el dueño del bucket y es el responsable de la seguridad de los datos que se encuentran en él.