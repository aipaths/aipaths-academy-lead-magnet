# Prompts del curso «Cómo crear agentes de IA con Claude que trabajan por vos en 40 minutos»

Todos los prompts de la guía, en orden. Copiá el que necesites o dale este archivo entero a tu agente.

## Dale esta guía a tu agente

### Adaptar un capítulo a tu negocio.

Cuándo: Antes de arrancar cada capítulo. Qué cambiar: El número del capítulo. Lo probamos por terminal: preguntó antes de tocar nada y devolvió los prompts del capítulo listos para adaptar. El PDF no siempre lo puede abrir; por eso el pedido apunta al .md.

```text
Leé prompts-del-curso.md, que está en esta carpeta. Voy por el capítulo 3. Antes de que use los prompts de ese capítulo, haceme las preguntas que hagan falta sobre mi negocio y adaptalos a mi caso. No crees ni cambies archivos hasta que te lo diga.
```

## Capítulo 3 · Las instrucciones

### Crear tus instrucciones.

Cuándo: Es lo primero que le pedís en la carpeta nueva. Qué cambiar: Tu nombre y, en una oración, qué hace tu negocio.

```text
Creá un archivo que se llame AGENTS.md con mis instrucciones. Mi nombre es Gonza y tengo una academia online donde enseño sobre inteligencia artificial, subo cursos y doy clases en vivo.
```

### Cambiar algo de tus instrucciones.

Cuándo: Cada vez que notes que el agente no sabe algo que debería saber siempre. Qué cambiar: Lo que va después de los dos puntos.

```text
Agregá esto a mis instrucciones: cuando te pregunte cómo viene la semana, me refiero a las ventas, los clics y las descargas.
```

### Probar que las leyó.

Cuándo: En una conversación nueva, después de crear el archivo. Qué cambiar: Nada. Si todavía no conectaste tus datos, te va a decir que no los tiene. Es lo esperado.

```text
¿Cómo viene la semana?
```

### Que te entreviste y arme la carpeta.

Cuándo: En vez de «Crear tus instrucciones», si preferís que te pregunte. Lleva unos minutos. Qué cambiar: Nada. Está escrito para cualquier negocio. Lo probamos hasta la primera pregunta: arranca con una por vez y no crea nada. La entrevista entera no la corrimos. Si al final crea más archivos de los que esperabas, decile cuáles sacar.

```text
Quiero que me ayudes a armar esta carpeta para que un agente trabaje con mi negocio. Antes de crear nada, haceme una entrevista.

Cómo quiero la entrevista:
- Una pregunta por vez. Esperá mi respuesta antes de pasar a la siguiente.
- Preguntas cortas y concretas. Si mi respuesta es vaga, repreguntá con un ejemplo.
- Si algo no lo sé, anotalo como pendiente y seguí. No lo completes vos.
- No me pidas contraseñas, claves ni datos personales de mis clientes.

Lo que tenés que averiguar:
1. Quién soy y a qué se dedica mi negocio, en dos o tres líneas.
2. Cómo gano plata: qué vendo, a quién y cómo llega un cliente hasta comprarme.
3. Qué miro para saber si el negocio va bien o mal.
4. Dónde están mis datos: en qué aplicaciones, planillas o archivos.
5. Qué tareas hago más de una vez por semana y no quisiera hacer más a mano.
6. Con cuál de esas tareas arrancamos. Elegila conmigo: la más chica que sirva.
7. Cómo quiero que me hables y qué no tenés que hacer nunca sin preguntarme.

Cuando termines, mostrame un resumen y esperá a que te diga que está bien. Recién ahí:
- Creá un archivo AGENTS.md con mis instrucciones: quién soy, cómo funciona el negocio, dónde está cada dato, qué me importa mirar y cómo quiero que trabajes conmigo. Que sea corto, menos de 200 líneas, con títulos. No hace falta crear un CLAUDE.md.
- Creá solamente las carpetas que hagan falta para la primera tarea, y anotá en el AGENTS.md para qué es cada una.
- Al final del AGENTS.md dejá una sección de pendientes con lo que no supe contestar.

Después decime qué archivos creaste y cuál sería el próximo paso para la primera tarea.
```

## Capítulo 4 · Conectar tus aplicaciones

### Saber qué camino te conviene.

Cuándo: Si no sabés si tu servicio va por conector, MCP o API. Qué cambiar: Lo que está entre corchetes.

```text
Uso [nombre del servicio] para [para qué lo usás]. ¿Cuál es la mejor forma de que te conectes para leer mis datos: un conector, un MCP o la API? Dame el paso a paso: de dónde sale la clave, cómo se crea, qué permisos le doy para que solamente pueda leer y dónde la guardo sin pegarla en el chat.
```

### Pedir el paso a paso de la API.

Cuándo: Cuando ya sabés que vas por la API. Qué cambiar: Tu servicio y qué datos querés leer.

```text
Estoy usando Supabase para la base de datos de mi página. Quiero que te conectes por la API de Supabase para leer mis ventas, los clics y las descargas. Dame el paso a paso: dónde consigo la clave y cómo la creo y cómo la guardo.
```

### Crear el archivo de la clave.

Cuándo: Con la clave ya creada en tu servicio. Qué cambiar: Nada. La clave la pegás vos en el archivo, nunca en el chat.

```text
Creá un archivo .env en esta carpeta para guardar la clave de la API de mi página y dejalo listo para que yo pegue la clave.
```

### Probar la conexión.

Cuándo: Después de guardar el .env. Qué cambiar: Nada.

```text
Hacé una prueba: fijate si te anda y si tenés acceso a mis datos.
```

### Comprobar que la clave no se va a subir.

Cuándo: Antes del capítulo 8, o ya mismo. Qué cambiar: Nada.

```text
¿El .env está protegido para que no se suba a GitHub? Si no lo está, protegelo.
```

### La primera pregunta real.

Cuándo: Con la conexión andando. Qué cambiar: Una pregunta de tu negocio. Otras que nombra Gonza: «¿Cuál es nuestro cuello de botella?» y «¿Qué sección de la página le interesa más a los usuarios?».

```text
¿Qué archivo de la página es el que más se descarga?
```

## Capítulo 5 · Skills

### El skill que trae tus datos.

Cuándo: Cuando la conexión del capítulo 4 ya funciona. Qué cambiar: Qué datos mirás, de qué servicio y qué período comparás. La última oración dejala: cuida tus datos aunque tu clave pueda escribir en la base. En el video se dice sin la última oración.

```text
Creá un skill que cuando te pregunte por ventas, clics o descargas, uses la API de mi página usando la clave que ya está guardada en el archivo .env. Traé de los últimos 7 días completos sin contar hoy y los 7 días anteriores, separados por el video del que vino cada persona. Nunca cambies nada en la base y nunca escribas la clave en otro archivo.
```

### Probar el skill de datos.

Cuándo: En una conversación nueva. Qué cambiar: Cualquier pregunta que dispare el skill.

```text
¿Cómo están las ventas?
```

### El primer borrador del reporte.

Cuándo: Antes de pedir el skill del reporte. Qué cambiar: Lo que querés ver cada mañana.

```text
Armame un reporte con un resumen de mis ventas, mis clics y mis descargas.
```

### Corregir el orden.

Cuándo: Con el borrador a la vista. Qué cambiar: El orden en que vos lo leés. El de Gonza sigue el camino de una persona hasta comprarle.

```text
Poné primero la gente nueva y de qué videos vino, después las visitas a la página y al final las ventas.
```

### Darle contexto a cada número.

Cuándo: Con el borrador a la vista. Qué cambiar: El período, si comparás de otra forma.

```text
Compará cada número con el promedio de los siete días anteriores.
```

### Convertir el reporte en un skill.

Cuándo: Recién cuando el reporte te gusta. Qué cambiar: Nada. Lo importante es la última parte: que lo guarde en la carpeta.

```text
Ahora armá un skill para generar este reporte con este formato y que lo guarde en una carpeta que se llama reportes, en un archivo con la fecha de hoy.
```

### Usar el skill del reporte.

Cuándo: En una conversación nueva, cuando quieras el reporte. Qué cambiar: Nada.

```text
Armame el reporte.
```

## Capítulo 6 · Que trabaje solo

### Darle un horario al reporte.

Cuándo: En la conversación de tu carpeta, cuando el skill del reporte ya funciona. Qué cambiar: La hora. Después abrí la tarea en Scheduled y correla una vez con Run now.

```text
Todos los días a las 8 y media de la mañana, armá el reporte diario.
```

## Capítulo 7 · Otro modelo la misma carpeta

### Probar que Codex leyó tus instrucciones.

Cuándo: Lo primero, en el proyecto nuevo de Codex sobre tu carpeta. Qué cambiar: Nada. No le des más contexto: la gracia es que lo saque de la carpeta.

```text
¿Cómo viene la semana?
```

### Decirle dónde están los skills.

Cuándo: Si Codex no encuentra tus skills o no agregó la línea solo. Qué cambiar: Nada.

```text
Agregá en el AGENTS.md una línea que diga dónde están los skills.
```

### Usar el skill del reporte desde Codex.

Cuándo: Después de agregar la línea de los skills. Qué cambiar: Nada.

```text
Armame el reporte de hoy.
```

### Comparar usando los reportes guardados.

Cuándo: Cuando ya hay reportes de días anteriores en la carpeta. Qué cambiar: Nada. En el video se dice sólo la pregunta. La segunda oración hace que lea los reportes en vez de volver a la base.

```text
¿Cómo vino hoy comparado con ayer? Usá los reportes de la carpeta.
```

## Capítulo 8 · Que trabaje aunque tu computadora esté apagada

### Subir la carpeta a GitHub.

Cuándo: Con la cuenta de GitHub creada, en la conversación de tu carpeta. Qué cambiar: Nada. Después comprobá que el .env quedó afuera: «¿El .env quedó fuera del repositorio?».

```text
Subí esta carpeta a un repositorio privado de GitHub.
```

### Que el skill funcione en la nube.

Cuándo: Después de cargar las variables en el entorno. Qué cambiar: Los nombres, si en tu entorno usaste otros. Si la aplicación lo deja en una rama nueva, pedile: «Pasalo a la rama principal y subilo al repositorio».

```text
Hacé que la skill que trae los datos use las variables SUPABASE_URL y SUPABASE_KEY cuando no encuentre el archivo .env.
```

### Las instrucciones de la tarea en la nube.

Cuándo: En el campo Instructions de la tarea nueva. Qué cambiar: La hora. Lo de la rama principal dejalo: sin eso, la tarea de mañana no ve el reporte.

```text
Todos los días a las ocho y media de la mañana, armá el reporte diario y guardalo en la rama principal del repositorio.
```

### Traer los reportes a tu computadora.

Cuándo: En la conversación de tu carpeta local, cuando quieras los reportes nuevos. Qué cambiar: Nada.

```text
Bajá los nuevos cambios del repositorio.
```

## Capítulo 9 · Un segundo agente

### Las instrucciones del agente de sistemas.

Cuándo: En una sesión nueva sobre la carpeta «Sistemas». Qué cambiar: El puesto y de qué se encarga. Si tu segundo trabajo es otro (atender consultas, armar presupuestos), describilo con la misma forma: quién es, de qué se encarga y cómo te lo cuenta.

```text
Creá un archivo AGENTS.md. Sos el agente de sistemas. Te encargás de la infraestructura de mis otros agentes: los repositorios de GitHub, dónde está guardada cada clave y las tareas programadas. Cuando algo falla, revisás qué pasó y me lo explicás en simple.
```

### El primer trabajo: una revisión de seguridad.

Cuándo: Con las instrucciones creadas, en la misma sesión. Qué cambiar: El nombre de la carpeta de tu primer agente.

```text
Revisá la carpeta de mi negocio y decime si hay alguna clave escrita en un archivo o algo que no debería estar subido a GitHub.
```

## Capítulo 10 · Sesiones y subagentes

### Pasarle una lectura pesada a un subagente.

Cuándo: Cuando el agente tiene que leer mucho y a vos sólo te importa el resultado. Qué cambiar: Qué tiene que leer.

```text
Usá un subagente para leer todos los reportes y traeme sólo un resumen.
```

### Que el subagente use un modelo más simple.

Cuándo: Justo después del anterior, en la misma conversación. Qué cambiar: El modelo, si usás otro. También sirve en un solo pedido: «Usá un subagente con un modelo más simple, como Haiku, para leer todos los reportes y traeme sólo un resumen.»

```text
Hacé lo mismo, pero que el subagente use un modelo más simple, como Haiku.
```

## Capítulo 11 · El gestor

### Las instrucciones del gestor.

Cuándo: En una sesión nueva sobre la carpeta «Gestor». Qué cambiar: Tus agentes y qué hace cada uno, en una línea por agente. Cuando sumes uno, pedile al gestor que lo agregue.

```text
Creá un archivo AGENTS.md. Sos el gestor de mi equipo. Por ahora tengo dos agentes: el de negocio, que arma los reportes con las ventas, y el agente de sistemas, que se encarga de los repositorios, las claves y las tareas programadas. Cuando te pida algo, pedíselo al agente que corresponda y traeme solamente el resultado.
```

### Un pedido que necesita a los dos.

Cuándo: Cuando algo te llama la atención y no sabés si es del negocio o de los sistemas. Qué cambiar: Lo que viste y qué le pedís a cada agente. Dejá la última oración: es la que hace que te llegue una respuesta y no dos.

```text
Las descargas bajaron esta semana. Pedile a mi negocio que mire de qué videos venían y a sistemas que revise si la medición y las tareas programadas siguen funcionando. Traeme una sola respuesta.
```

### Que el gestor reparta un trabajo grande.

Cuándo: Cuando un trabajo se divide en partes que no se pisan. Qué cambiar: El trabajo, en cuántas partes y dónde querés el resultado. Así como está, el final pide «todos los reportes»: si querés los resúmenes guardados, cambialo por «dejame los tres resúmenes».

```text
Quiero tres resúmenes de los reportes, uno por tema: ventas, clics y descargas. Dividilo en tres sesiones nuevas y en la carpeta de mi negocio dejame todos los reportes.
```

### Un agente que reparte entre sus propias sesiones.

Cuándo: En la sesión de un agente (acá, sistemas), para una mejora grande de su trabajo. Qué cambiar: La mejora y para qué. Dejá la última oración: sin ella, en nuestra prueba abrió una sola sesión. Este pedido cambia el reporte, que vive en la carpeta del otro agente. Si no querés que el agente de sistemas toque esa carpeta, pedíselo al de negocio.

```text
Para este sistema necesito hacer que el reporte diario compare cada número con el de la semana anterior, para darme cuenta el mismo día si algo baja. Generá todas las sesiones de agentes de sistemas que necesites para resolverlo. Partí el trabajo en varias sesiones, una por cada parte.
```
