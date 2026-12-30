---
name: pasar-la-charla
description: Resumir una conversación larga en un bloque listo para pegar, para seguirla en un chat nuevo o pasársela a otra persona, con decisiones, pendientes, archivos y próxima acción, y sin contraseñas ni datos personales. Disparar con "pasá esto a un chat nuevo", "resumime la charla para seguir después", "armá el traspaso", "se lo tengo que pasar a mi socio".
---

# Pasar la charla

Una conversación larga se vuelve lenta y el asistente empieza a perder lo que se dijo al
principio. Abrir un chat nuevo lo resuelve si lo importante viaja con uno. Esta skill
arma ese resumen de modo que quien lo reciba pueda seguir sin haber leído nada de lo
anterior.

## Pasos

1. **Preguntá para qué se va a usar**, si no está dicho: seguir el mismo trabajo en un
   chat nuevo, o pasárselo a una persona. Para un chat nuevo sirve el detalle de trabajo;
   una persona necesita más contexto y menos jerga de la charla.
2. **Recorré la conversación entera**, desde el primer mensaje. Lo del principio es lo
   que más se pierde.
3. **Completá las secciones del formato.** Si una queda vacía, escribí "nada".
4. **Guardá el porqué de cada decisión.** Sin el motivo, el chat nuevo la vuelve a
   discutir o la cambia sin saber qué rompía.
5. **Anotá lo que se descartó y por qué.** Evita que la próxima sesión proponga lo
   mismo otra vez.
6. **No copies lo que ya vive en un archivo o un link.** Nombralo y decí qué tiene. Si
   el chat nuevo no va a poder verlo, avisale al usuario que lo adjunte.
7. **Tapá lo sensible** (ver abajo).
8. **Releé el bloque como si no supieras nada.** Lo que no se entiende solo, aclaralo.

## Qué se tapa

Reemplazá por una marca entre corchetes, sin dejar el valor original. Si el dato hace
falta para continuar, decile al usuario que lo pase por otro medio.

- Contraseñas, claves, códigos de acceso y tokens: `[clave del banco: pedirla aparte]`.
- Números de documento, de tarjeta o de cuenta.
- Teléfonos, direcciones y mails de terceros que no hacen falta para seguir.
- Datos de salud o de plata de otras personas, salvo que sean el tema del trabajo.

## Formato de salida

Un solo bloque de texto, listo para copiar:

```
TRASPASO: [tema], [fecha y hora]
Cierto al momento de escribirlo; si pasaron días, confirmá el estado antes de actuar.

Objetivo: [qué se quiere lograr y para quién]
Decisiones tomadas:
- [decisión], porque [motivo]
Hecho:
- [lo terminado y dónde quedó]
Falta:
- [pendiente], en orden
Archivos y links:
- [nombre o link]: [qué contiene]
Descartado:
- [opción], porque [motivo]
Preferencias del usuario: [tono, formato, cosas que pidió no hacer]
Dudas abiertas: [lo que nadie resolvió todavía]
Próxima acción: [un solo paso concreto para arrancar]
```

Debajo del bloque, fuera de él, decile al usuario qué archivos tiene que adjuntar en el
chat nuevo y qué datos tapaste.

## Ejemplo corto

Después de dos horas armando la propuesta para un cliente:

```
TRASPASO: propuesta de rediseño para la panadería, 12/05 a las 18:40
Cierto al momento de escribirlo; si pasaron días, confirmá el estado antes de actuar.
Objetivo: propuesta de dos páginas para que el dueño apruebe el rediseño del local.
Decisiones tomadas:
- Tres paquetes de precio en vez de uno, porque el cliente pidió poder elegir.
- Sin fechas de obra, porque dependen del permiso municipal.
Hecho:
- Texto de la página 1, aprobado por el usuario (archivo "propuesta-v3").
Falta:
- Tabla de precios de la página 2 y, después, el mail de envío.
Archivos y links:
- "propuesta-v3": texto vigente. "costos": planilla con los materiales.
Descartado:
- Incluir fotos de otros trabajos, porque el cliente ya las vio en la reunión.
Dudas abiertas: si el paquete intermedio incluye la iluminación.
Próxima acción: armar la tabla de precios con la planilla "costos".
```

## Evitar

- Contar la charla en orden cronológico. Importa el estado actual.
- Dejar una clave "por si hace falta".
- Presentar como decidido algo que sólo se conversó.
- Omitir la fecha o el aviso de que el estado puede haber cambiado.

## Crédito

Idea inspirada en `handoff` de `mattpocock/skills` (MIT). Esta versión está escrita de
cero.
