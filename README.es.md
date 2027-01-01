# Registro de consultas

**Un registro de consultas para pequeñas empresas, local ante todo, sin cuenta, sin suscripción: borradores de seguimiento escritos en español, inglés y francés, interfaz en 76 idiomas.**

**Herramienta en vivo:** https://oviainc.github.io/reply-register/

![Flujo de trabajo: registrar la consulta, temporizador de primera respuesta, seguimiento desde el registro](assets/workflow.svg)

![Vista previa de la herramienta: tabla del registro y cifras del panel](assets/preview.svg)

## Qué construimos

Construimos este registro contra la forma silenciosa en que las pequeñas empresas pierden trabajo: llega una consulta, el día avanza y, cuando alguien responde, la persona que escribió ya se fue a otra parte. La consulta nunca fue rechazada. La respuesta simplemente nunca llegó a tiempo. Aquí, cada consulta se registra una vez, se cronometra desde el momento en que llega y se sigue desde su propio registro.

Con esta herramienta, podemos:

- Abrimos con una **empresa ficticia de demostración**, Verano Studio, cuyas consultas de demostración en inglés, francés y español llevan un aviso claramente indicado, para que los temporizadores, la lista de vencidas y los borradores de seguimiento ya tengan con qué trabajar; un clic borra la demostración para siempre y empieza de vacío
- Registrar **cada consulta entrante** en un solo lugar: fecha y hora de recepción, canal (correo, teléfono, formulario web, redes sociales, en persona u otro), nombre del contacto, dato de contacto, asunto e idioma de la consulta (español, inglés o francés)
- Mantener un **temporizador de primera respuesta en vivo** en cada consulta abierta, que cuenta el tiempo desde su llegada, para que la espera sea visible en el registro en lugar de vivir en la memoria
- Registrar el momento en que se envía la **primera respuesta**, en la propia consulta, para que el tiempo de respuesta sea un hecho del registro y no una estimación posterior
- Guardar un **tiempo objetivo de primera respuesta en horas** (8 horas por defecto) en el perfil del negocio, y juzgar cada consulta abierta solo contra ese objetivo
- Ver el registro de un vistazo en un **panel**: consultas abiertas, consultas respondidas, el tiempo medio de primera respuesta entre las consultas ya respondidas y el número de consultas que superaron el objetivo
- Leer la **lista de consultas vencidas** en el mismo panel: cada consulta abierta que lleva esperando más que el objetivo, nombrada con su contacto, su asunto y cuánto lleva abierta
- Redactar un **borrador de seguimiento** para cualquier consulta abierta o respondida, en español, inglés o francés, construido solo desde el registro: el nombre del contacto, el asunto, el nombre del negocio, y cuánto lleva abierta la consulta o cuándo se envió la primera respuesta
- **Registrar cada seguimiento en la consulta** cuando se redacta un borrador, con su fecha y su idioma, para que el registro muestre cuántas veces ya se escribió a una persona, y cuándo
- Mantener un **perfil del negocio** (nombre y contacto) del que se nutren los borradores, para que cada seguimiento lleve el nombre correcto y la forma correcta de responder
- Registrar el **resultado de cada consulta**, con su fecha: se convirtió en cliente, se fue a otra parte, sin respuesta, o no encaja; una consulta con un resultado registrado sale de la lista de abiertas y de la lista de vencidas, y borrar el resultado la reabre
- Leer la **vista Por canal**: cada canal por el que el registro ha recibido consultas, con su número de consultas, cuántas tienen una primera respuesta, el tiempo mediano de primera respuesta en ese canal, y cuántas están vencidas ahora mismo, para que el canal más lento sea una cifra y no una sensación
- Leer la **vista Por idioma**: cada idioma en el que el registro ha recibido consultas, con su número de consultas, cuántas tienen una primera respuesta, el tiempo mediano de primera respuesta en ese idioma, y cuántas están vencidas ahora mismo, para que un idioma que espera más sea un hueco de cobertura con una cifra, y no una sensación
- Leer la **vista Por objetivo de primera respuesta**: cada consulta releída contra el tiempo objetivo guardado en el perfil del negocio, con cuántas primeras respuestas llegaron dentro de él, cuántas después, cuántas consultas abiertas ya lo superaron, cuántas siguen dentro, cuántas se cerraron sin ninguna primera respuesta registrada, y la parte de las primeras respuestas que llegaron dentro del objetivo, para que cumplir la promesa sea una cifra y no una sensación
- Leer la **vista Por seguimiento**: cada consulta releída según cuántos seguimientos ha tenido realmente, ninguno todavía, uno, dos, o tres o más, con la parte de las consultas con al menos un seguimiento y cuántas siguen abiertas sin ningún seguimiento todavía, para que la persistencia sea una cifra y no una intención
- Leer la **vista Por mes**: cada consulta releída según el mes civil en que llegó, el mes más reciente primero, con cuántas llegaron ese mes, cuántas tienen una primera respuesta, el tiempo mediano de primera respuesta de ese mes, y su parte de todas las consultas, con las consultas sin fecha utilizable aparte, para que la tendencia en el tiempo sea una cifra y no un recuerdo
- Leer la **vista Por día de la semana**: cada consulta releída según el día de la semana en que llegó, de lunes a domingo, con cuántas llegaron cada día, cuántas tienen una primera respuesta, el tiempo mediano de primera respuesta de ese día, y cuántas están vencidas ahora, con las consultas sin fecha utilizable aparte, para que el día que más espera sea una cifra y no una sensación
- Leer la **vista Por año**: cada consulta releída según el año civil en que llegó, el año más reciente primero, con cuántas llegaron ese año, cuántas tienen una primera respuesta, el tiempo mediano de primera respuesta de ese año, y cuántas están vencidas ahora, con las consultas sin fecha utilizable aparte, para que un año se lea contra el año anterior desde el propio registro
- Leer la **vista Resultados de las consultas**: cada resultado contado con su parte de las consultas decididas, las consultas que siguen abiertas, la conversión entre las consultas decididas y entre todas las consultas, y el tiempo medio hasta el resultado, todo leído desde los resultados en el registro
- Exportar e importar una **copia de seguridad JSON** de todo: consultas, resultados, seguimientos, el perfil del negocio y el tiempo objetivo

## Para quién lo construimos

Profesionales independientes, oficios, consultoría, estudios, comercios y pequeños equipos de servicio que reciben consultas por más de un canal, las responden entre otras tareas y trabajan con contactos en más de un idioma. En especial, equipos que saben que las consultas quedan sin respuesta, pero no pueden señalar cuáles, cuánto esperaron ni si alguien hizo seguimiento.

## Idiomas, como debe ser

La interfaz lleva el conjunto completo de idiomas de OVIA: un **selector de 76 idiomas**, el inglés como fuente, los textos de interfaz en francés y español redactados a mano, y los otros 73 idiomas pasando por el mismo flujo de traducción que el sitio de OVIA. Cada etiqueta sigue la elección: el panel, el formulario, el registro, la redacción y los ajustes. Cada consulta lleva también **su propio idioma**, registrado cuando se anota, y los borradores de seguimiento se redactan en español, inglés o francés, a elección por borrador. La redacción de cada uno de esos tres idiomas está escrita en ese idioma, y no pasada por una traducción automática palabra por palabra.

## Cómo funciona la ventaja

- **Sus datos se acumulan aquí.** Cada consulta registrada, cada primera respuesta cronometrada y cada seguimiento anotado hacen que el registro sea una imagen más fiel de la rapidez real con la que responde el negocio. Ese historial creciente y estructurado es un costo de cambio que ninguna bandeja de entrada vacía puede igualar.
- **La profundidad de idiomas es el nicho.** Las herramientas mundiales de bandeja de entrada suelen añadir idiomas como una capa fina de traducción. Escribimos todo el flujo y los borradores, en español, inglés y francés desde el principio, y la interfaz lleva 76 idiomas.
- **El temporizador está ligado al registro.** La espera, el objetivo y la respuesta están en la misma consulta, para que el retraso se lea desde el propio registro: qué consulta se está desviando, y por cuánto, se ve antes de que la espera cueste el trabajo, y no reconstruido de memoria después.
- **La rapidez se lee por canal.** Un promedio sobre todos los canales esconde aquel en el que las consultas esperan. El registro relee cada canal por sí mismo, con la espera mediana, para que el canal que necesita trabajo sea el que el registro nombra.
- **La rapidez se lee por idioma.** Un promedio sobre todos los idiomas esconde aquel en el que las consultas esperan a alguien que pueda responder en él. El registro relee cada idioma por sí mismo, con la espera mediana, para que el idioma que necesita cobertura sea el que el registro nombra.
- **La rapidez se lee contra el objetivo.** Un tiempo medio de primera respuesta nunca dice si la promesa se cumplió. El registro relee cada consulta contra el objetivo que guardó, y da la parte de las primeras respuestas que llegaron dentro de él, para que la promesa se compruebe desde el registro, y no de memoria.
- **La persistencia se relee, no se supone.** La mayoría de las consultas se abandonan tras un seguimiento, mientras las guías sitúan el rango útil en tres a cinco antes de un mensaje de cierre. El registro relee cada consulta según los seguimientos realmente registrados en ella, para que las consultas que nadie ha seguido todavía las nombre el propio registro.
- **El tiempo se relee, no se totaliza.** Un solo total de todos los meses aplana la tendencia: un mes cargado oculta uno tranquilo, y un mes en que la rapidez bajó desaparece dentro del año. El registro relee cada mes solo, desde las fechas de llegada ya registradas, para que el mes se compare con el mes desde el propio registro.
- **La rapidez se lee por día de la semana.** Un promedio de toda la semana oculta el día en que las consultas esperan: un viernes por la tarde y un día de fin de semana llevan otra espera que un martes por la mañana. El registro relee cada día solo, de lunes a domingo, con la espera mediana, para que el día que necesita cobertura sea el que el registro nombra.
- **Los años se releen, no se totalizan.** Un solo total de todos los años aplana el registro: un año ocupado esconde un año lento, y un año en que la rapidez bajó desaparece dentro del conjunto. El registro relee cada año solo, desde las fechas de llegada ya registradas, para que el balance anual compare año contra año, con las estaciones retiradas.
- **Los resultados cierran el círculo.** Un registro que solo cronometra respuestas no puede decir si las respuestas ganaron trabajo. Cada resultado registrado convierte el registro en un historial de conversión: qué consultas se convirtieron en clientes, cuáles se fueron a otra parte, y cuánto tardó una decisión, en el historial de la propia consulta.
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
