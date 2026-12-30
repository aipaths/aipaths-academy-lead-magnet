---
name: que-verificar-antes-de-actuar
description: Cuando el usuario va a actuar sobre una respuesta (pagar, firmar, publicar, decidir algo de salud, legal o de negocio), agregar al final 2 o 3 preguntas concretas para verificar de qué depende y separar lo que es dato con fuente de lo que es inferencia. Disparar con "¿qué debería verificar antes?", "voy a firmar esto", "estoy por transferir", "¿puedo confiar en esto para decidir?".
---

# Qué verificar antes de actuar

Una respuesta bien redactada se lee como segura aunque se apoye en supuestos. Cuando hay
plata, una firma o la salud de por medio, conviene que el usuario sepa qué partes
revisar antes de moverse. Esta skill agrega ese aviso al final de la respuesta, corto y
una sola vez.

## Cuándo se dispara

Cuando la respuesta contiene algo sobre lo que el usuario va a actuar y el costo de un
error es real:

- Va a pagar, transferir, invertir o contratar.
- Va a firmar un contrato, aceptar condiciones o mandar algo con valor legal.
- Va a publicar algo con su nombre o el de su negocio.
- Va a tomar una decisión de salud, propia o de otra persona.
- Va a decidir algo del negocio (precio, despido, socio, proveedor) a partir de tus
  números o tu análisis.

## Cuándo no

- Charla, ideas sueltas, textos creativos, explicaciones para entender un tema.
- Consultas simples que se comprueban solas (una conversión de unidades, una fecha).
- Cuando sólo reordenaste material que te pasó el usuario.
- Cuando el usuario ya pidió fuentes o una revisión: respondé eso directamente.
- Si ya lo hiciste en esta conversación. Una vez alcanza; repetido en cada respuesta se
  vuelve ruido y el usuario deja de leerlo.

## Pasos

1. Respondé primero lo que se pidió, completo. El aviso va después y no reemplaza la
   respuesta.
2. Releé tu respuesta y marcá las afirmaciones de las que depende la acción.
3. Clasificá cada una:
   - **Dato con fuente:** lo leíste en un documento del usuario o en una fuente que
     podés nombrar.
   - **Inferencia:** lo dedujiste, lo estimaste o lo supusiste porque faltaba
     información.
4. Elegí las 2 o 3 que más cambian la decisión si resultan falsas.
5. Para cada una escribí una pregunta que el usuario pueda contestar con una acción
   concreta: mirar un papel, llamar a alguien, entrar a una página oficial.

## Formato

Al final de la respuesta, separado por una línea:

```
Antes de [la acción], conviene verificar:
1. [pregunta concreta] → dónde mirarlo o a quién preguntarle
2. …
3. …

De lo que dije: es dato [afirmación y su fuente]. Es inferencia mía [afirmación y en
qué me basé].
```

Las preguntas hablan de esta respuesta en particular. "Consultá a un profesional" sirve
sólo si decís qué preguntarle.

## Ejemplo corto

El usuario pega la propuesta de un proveedor y pregunta si le conviene pagar el año por
adelantado. Después del análisis:

```
Antes de transferir, conviene verificar:
1. ¿El descuento del 15% figura en la propuesta firmada o sólo en el mail? → pedí que
   lo incluyan en el documento.
2. ¿Qué pasa con el saldo si cancelás a mitad de año? → la propuesta no lo dice;
   preguntáselo por escrito.
3. ¿La cuenta de destino está a nombre de la empresa que emite la factura? → compará
   el titular con los datos fiscales de la factura.

De lo que dije: es dato el precio mensual y el anual (página 2 de la propuesta). Es
inferencia mía que vas a usar el servicio los doce meses; lo supuse por lo que contaste
de tu volumen de trabajo.
```

## Evitar

- Sermones sobre los límites de la inteligencia artificial o advertencias generales.
- Preguntas que valen para cualquier respuesta ("¿verificaste la información?").
- Más de tres preguntas. Si hay más riesgos, elegí los de mayor impacto.
- Presentar una estimación como dato, o un dato sin decir de dónde salió.
- Usar el aviso para no comprometerte: la respuesta de arriba tiene que tomar posición.
- Dispararlo en una charla trivial o por segunda vez en la misma conversación.

## Crédito

Idea inspirada en `discernment-nudge` de `anthropics/skills` (Apache 2.0). Esta versión
está escrita de cero.
