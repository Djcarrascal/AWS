Respuestas a preguntas de reflección:

¿Qué podía hacer el usuario justo después de crearlo, antes de adjuntarle una política? ¿Por qué?
R/ El usuario no puede realizar ninguna acción sobre los servicios de aws por 2 razones, primero el implicit deny y segundo el principio de minimo privilegio.

En el error del paso 13, ¿qué tres datos te dice el mensaje?
R/ Los 3 datos que me arroja el mensaje de error son: Quien intentó realizar la acción, que acción fue denegada y sobre que recurso se intentó ejecutar.

¿Por qué cambió el Arn al renombrar el usuario?
R/ El Arn cambió porque el Arn es el identificador único del usuario, por lo tanto, al cambiar el nombre del usuario, cambia su Arn. 

¿Por qué AWS obliga a borrar las llaves antes de borrar el usuario?
R/ AWS obliga a borrar las llaves antes de borrar el usuario para evitar un bloqueo por parte de AWS al no poder eliminar el usuario y queden huerfanas

¿Qué pasaría si le hubieras dado AdministratorAccess en vez de solo lectura? ¿En qué caso real estaría justificado?
R/ Con AdministratorAccess el usuario tendria control total sobre la cuenta, es decir, podria realizar acciones administrativas sobre todos los servicios de AWS. Estaría justificado en el caso de un administrador de sistemas o un usuario de confianza que necesita acceso total a la cuenta.