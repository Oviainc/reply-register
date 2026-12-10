# Registro de consultas

**Un registro de consultas trilingüe para pequeñas empresas, local ante todo, sin cuenta, sin suscripción.**

**Herramienta en vivo:** https://oviainc.github.io/reply-register/

![Flujo de trabajo: registrar la consulta, temporizador de primera respuesta, seguimiento desde el registro](assets/workflow.svg)

![Vista previa de la herramienta: tabla del registro y cifras del panel](assets/preview.svg)

## Qué construimos

Construimos este registro contra la forma silenciosa en que las pequeñas empresas pierden trabajo: llega una consulta, el día avanza y, cuando alguien responde, la persona que escribió ya se fue a otra parte. La consulta nunca fue rechazada. La respuesta simplemente nunca llegó a tiempo. Aquí, cada consulta se registra una vez, se cronometra desde el momento en que llega y se sigue desde su propio registro.

Con esta herramienta, podemos:

- Registrar **cada consulta entrante** en un solo lugar: fecha y hora de recepción, canal (correo, teléfono, formulario web, redes sociales, en persona u otro), nombre del contacto, dato de contacto, asunto e idioma de la consulta (español, inglés o francés)
- Mantener un **temporizador de primera respuesta en vivo** en cada consulta abierta, que cuenta el tiempo desde su llegada, para que la espera sea visible en el registro en lugar de vivir en la memoria
- Registrar el momento en que se envía la **primera respuesta**, en la propia consulta, para que el tiempo de respuesta sea un hecho del registro y no una estimación posterior
- Guardar un **tiempo objetivo de primera respuesta en horas** (8 horas por defecto) en el perfil del negocio, y juzgar cada consulta abierta solo contra ese objetivo
- Ver el registro de un vistazo en un **panel**: consultas abiertas, consultas respondidas, el tiempo medio de primera respuesta entre las consultas ya respondidas y el número de consultas que superaron el objetivo
- Leer la **lista de consultas vencidas** en el mismo panel: cada consulta abierta que lleva esperando más que el objetivo, nombrada con su contacto, su asunto y cuánto lleva abierta
- Redactar un **borrador de seguimiento** para cualquier consulta abierta o respondida, en español, inglés o francés, construido solo desde el registro: el nombre del contacto, el asunto, el nombre del negocio, y cuánto lleva abierta la consulta o cuándo se envió la primera respuesta
- **Registrar cada seguimiento en la consulta** cuando se redacta un borrador, con su fecha y su idioma, para que el registro muestre cuántas veces ya se escribió a una persona, y cuándo
- Mantener un **perfil del negocio** (nombre y contacto) del que se nutren los borradores, para que cada seguimiento lleve el nombre correcto y la forma correcta de responder
- Exportar e importar una **copia de seguridad JSON** de todo: consultas, seguimientos, el perfil del negocio y el tiempo objetivo

## Para quién lo construimos

Profesionales independientes, oficios, consultoría, estudios, comercios y pequeños equipos de servicio que reciben consultas por más de un canal, las responden entre otras tareas y trabajan con contactos en más de un idioma. En especial, equipos que saben que las consultas quedan sin respuesta, pero no pueden señalar cuáles, cuánto esperaron ni si alguien hizo seguimiento.

## Trilingüe, como debe ser

La interfaz cambia entre **español, English y Français**, y cada etiqueta se mueve con ella: el panel, el formulario, el registro, la redacción y los ajustes. Cada consulta lleva también su propio idioma, registrado cuando se anota, y los borradores de seguimiento se redactan en español, inglés o francés, a elección por borrador. La redacción de cada idioma está escrita en ese idioma, y no pasada por una traducción automática palabra por palabra.

## Cómo funciona la ventaja

- **Sus datos se acumulan aquí.** Cada consulta registrada, cada primera respuesta cronometrada y cada seguimiento anotado hacen que el registro sea una imagen más fiel de la rapidez real con la que responde el negocio. Ese historial creciente y estructurado es un costo de cambio que ninguna bandeja de entrada vacía puede igualar.
- **La profundidad de idiomas es el nicho.** Las herramientas mundiales de bandeja de entrada suelen añadir idiomas como una capa fina de traducción. Escribimos todo el flujo, la interfaz y los borradores, en español, inglés y francés desde el principio.
- **El temporizador está ligado al registro.** La espera, el objetivo y la respuesta están en la misma consulta, para que el retraso se lea desde el propio registro: qué consulta se está desviando, y por cuánto, se ve antes de que la espera cueste el trabajo, y no reconstruido de memoria después.
- **Los seguimientos se mantienen honestos.** Un borrador construido solo desde el registro solo puede decir lo que el registro respalda: quién escribió, sobre qué, y cuánto lleva la espera. Nada se inventa para rellenar una plantilla.
- **Se integra en el trabajo diario.** Registrar, responder y hacer seguimiento no son tareas puntuales; son el ritmo diario de ganar trabajo. Una herramienta que se sienta en ese ritmo permanece.
- **Los contactos lo ven.** Cada seguimiento que recibe un contacto se redactó desde un registro que cronometró la espera, y ese cuidado se ve en la propia respuesta.

## Local ante todo y privado

No hay cuenta ni servidor. Todo se guarda solo en el almacenamiento local del navegador, en el dispositivo donde se usa. Nada se envía a ninguna parte. Exporte una copia de seguridad con regularidad, e impórtela en otro dispositivo cuando lo necesite.

## Uso

Abra la herramienta, añada una vez el nombre y el contacto del negocio, fije el tiempo objetivo de primera respuesta y registre la próxima consulta en el momento en que llegue. Ningún paso de registro se interpone.

## La versión gestionada: Never Miss a Customer

El Registro de consultas es la puerta de entrada gratuita de **Never Miss a Customer**, el sistema de OVIA que mantiene cada consulta respondida a tiempo. El registro, los temporizadores y los borradores de seguimiento viven aquí, en el navegador, sin costo, y los registros siguen siendo suyos. Cuando el volumen supera el tiempo disponible, el sistema gestionado toma el mismo ritmo: cada canal vigilado a medida que llegan las consultas, cada primera respuesta cronometrada contra el objetivo, cada consulta vencida señalada antes de que la espera se convierta en un cliente perdido, y seguimientos preparados desde el registro para cada consulta abierta. La herramienta sigue siendo gratuita en cualquier caso; el servicio está simplemente ahí cuando el trabajo merece delegarse.

## Licencia

MIT, ver `LICENSE`.
