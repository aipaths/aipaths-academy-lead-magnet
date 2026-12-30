---
name: que-no-suene-a-ia
description: Revisar un texto en español y sacarle las señas de texto hecho por IA sin cambiarle el sentido, o sólo marcarlas. Disparar con "que no suene a IA", "sacale lo de ChatGPT", "esto suena a robot", "marcame qué suena a IA".
---

# Que no suene a IA

Revisá un texto y sacale los giros que delatan a un modelo. El sentido, los datos y la voz
del autor quedan como estaban. El lector tiene que encontrar la misma información, dicha
como la diría una persona que conoce el tema.

## Pasos

1. Leé el texto entero. Anotá para quién es y qué quiere lograr (vender, avisar, explicar).
2. Si el usuario pasó textos propios, miralos antes: ese es el tono al que hay que volver.
3. Buscá los patrones de la lista. Si un giro aparece una vez y funciona, dejalo. Lo que
   delata es la repetición.
4. Reescribí sólo las frases marcadas. Si al sacar el adorno no queda nada, borrá la frase.
5. Releé el resultado completo y revisá que no hayas cambiado un patrón por otro.

## Patrones

Los «después» de abajo usan datos que el autor ya dio. Si el dato falta, pedilo.

**1. Contraste armado: «no es X, es Y».** Decí directamente lo que es.
- Antes: «No es un simple café, es una experiencia.»
- Después: «Tostamos el café acá, los martes.»

**2. Tríadas de adorno.** Tres adjetivos o tres sustantivos puestos por ritmo. Dejá el que
aporta un dato.
- Antes: «Un servicio rápido, confiable y eficiente.»
- Después: «Entregamos en 48 horas.»

**3. Cierre de frase célebre.** La última línea suena a póster y no agrega nada.
- Antes: «Porque al final del día, lo que importa son las personas.»
- Después: (se borra; el párrafo termina en el dato anterior)

**4. Palabras infladas.** «Potenciar», «impulsar», «sumergirse», «desbloquear», «robusto»,
«integral», «clave», «fundamental», «en el mundo de hoy», «cabe destacar», «un abanico de».
- Antes: «En el mundo de hoy, potenciar tu presencia digital es clave.»
- Después: «Si te buscan en Google y no aparecés, le compran a otro.»

**5. Raya larga como muletilla.** Una raya cada dos frases para meter un remate. Usá punto,
coma o dos puntos.
- Antes: «El turno se confirma por WhatsApp — sin llamadas, sin esperas.»
- Después: «El turno se confirma por WhatsApp. No hace falta llamar.»

**6. Pregunta retórica con respuesta inmediata.**
- Antes: «¿El resultado? Clientes más contentos.»
- Después: «Desde marzo bajaron los reclamos.» (sólo si el dato está en el texto)

**7. Entusiasmo de chatbot.** «¡Claro!», «¡Excelente pregunta!», «¡Espero que te sirva!»,
«No dudes en consultarme», emojis en cada línea.
- Antes: «¡Hola! ¡Qué bueno que nos escribas! Con gusto te cuento sobre los horarios.»
- Después: «Hola, Laura. Abrimos de lunes a sábado, de 9 a 18.»

**8. Resumen al final.** «En resumen», «en definitiva», «en conclusión», seguido de lo que
ya se dijo. En un texto corto se borra la frase entera.
- Antes: «En resumen, elegir bien al contador te ahorra tiempo y plata.»

**9. Anuncio antes de decir.** «Vamos a ver», «a continuación te cuento», «hablemos de».
- Antes: «Veamos por qué es importante facturar a tiempo.»
- Después: «Si facturás tarde, cobrás tarde.»

**10. Importancia inflada.** Todo «marca un antes y un después» o «revoluciona» algo.
- Antes: «Esta actualización marca un hito en la forma de gestionar turnos.»
- Después: «Ahora podés mover un turno sin cancelarlo.»

**11. Gerundio de relleno al final de la frase.** «Garantizando», «permitiendo», «logrando».
- Antes: «Automatizamos los recordatorios, garantizando una mejor experiencia.»
- Después: «El recordatorio sale solo, un día antes.»

**12. Autoridad prestada.** «Los expertos coinciden», «diversos estudios muestran», sin
decir cuáles. Si hay fuente, nombrala. Si no hay, sacá la frase y avisá al usuario.

**13. Conectores de ensayo escolar.** «Además», «por otro lado», «asimismo» y «sin embargo»
abriendo un párrafo tras otro. Dejá el conector sólo donde hay una relación real.

**14. Frases todas del mismo largo.** Si todas miden lo mismo, el texto suena a metrónomo.
Juntá dos o cortá una, según cómo lo diría alguien hablando.

**15. Formato de adorno.** Negritas en media frase, un subtítulo cada dos líneas, listas de
tres ítems para una idea que entra en una oración. Pasalo a prosa.

**16. Vaguedad cortés.** «Puede variar según cada caso», «depende de múltiples factores».
Si el texto no trae el dato concreto, pedíselo al usuario. No lo inventes.

## Qué no tocar

- Citas textuales, aunque tengan alguno de estos patrones.
- Números, fechas, precios, nombres propios y términos técnicos.
- Modismos y muletillas que el autor usa en sus otros textos. Si escribe «che» o «ojo», queda.
- El registro: voseo, tuteo o usted, igual que el original.
- Los hechos. Si para que suene bien falta un dato, se pregunta.

## Modo «sólo marcá»

Si el usuario pide «marcá, no reescribas», devolvé el texto intacto y abajo una lista. En
cada ítem: la frase citada, el número de patrón y una sugerencia de una línea.

## Formato de salida

1. El texto corregido, completo y listo para copiar.
2. «Qué cambié»: hasta cinco líneas con los cambios de más peso.
3. «Te pregunto»: los datos que faltan para reemplazar una frase vaga. Sólo si hay alguno.

## Ejemplo

Pedido: «Sacale lo de ChatGPT a este posteo.»

Antes: «¿Cansado de perder tiempo con las facturas? En el mundo de hoy, la gestión eficiente
es clave. Nuestro estudio no es sólo un servicio contable — es tu aliado estratégico.
Rápido, cercano y confiable. ¡No dudes en escribirnos!»

Después: «Si las facturas te comen la tarde del viernes, las hacemos nosotros. Trabajamos
con comercios y monotributistas. Escribinos y te decimos cuánto sale.»

Te pregunto: en qué zona atienden, para sumarlo.

## Evitar

- No agregues datos, cifras ni anécdotas que no estaban en el original.
- No conviertas todo en frases cortas y secas. Eso también suena a máquina.
- No corrijas el estilo del autor para llevarlo a un español neutro.
- No prometas que el texto va a pasar un detector de IA. La skill mejora la lectura.

## Crédito

Idea inspirada en `blader/humanizer` (licencia MIT). Esta versión está escrita de cero, con
patrones y ejemplos pensados para el español.
