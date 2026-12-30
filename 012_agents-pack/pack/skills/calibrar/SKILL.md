---
name: calibrar
description: "Convertir una corrección del usuario en una regla escrita dentro de la skill que corresponde, para que la próxima vez salga bien sin repetirla. También anota correcciones para aplicarlas después. Disparar con 'no me gusta así', 'ya te lo dije', 'siempre va con…', 'nunca…', 'anotalo para después', 'qué notas hay pendientes'."
---

# Calibrar

Cuando el usuario corrige algo que salió de una skill, escribí la corrección en esa skill. Una
corrección que queda sólo en la conversación se pierde al cerrarla, y el usuario la tiene que
repetir la próxima vez.

El usuario casi nunca dice «calibrá». Lo dice corrigiendo: «no me gusta así», «no me mandes más
esto», «ya te lo dije», «siempre va con…», «nunca…», «acordate de que…».

## 1. Decidí si vale para otras veces

Vale para otras veces si habla de cómo hacer ese tipo de trabajo:

- Usa «siempre», «nunca», «otra vez», «ya te lo dije» o «para todos».
- Es la segunda vez que corrige lo mismo.
- Describe una preferencia estable: tono, largo, formato, palabras que no usa.

Es de una sola vez si habla de este caso: «en este mail sacá el precio», «hoy hacelo más corto».
Aplicala y seguí, sin escribir ninguna regla.

Si no queda claro, preguntá en una línea: «¿Lo dejo como regla para las próximas veces o es sólo
para este?».

## 2. Encontrá la skill dueña

- Es la que usaste para producir lo que el usuario corrigió, o la que él nombra.
- Si usaste dos, elegí la que decide ese punto. El tono de un mail lo decide la skill de mails,
  aunque el pedido haya pasado antes por otra.
- Si no existe una skill para eso, decilo y ofrecé dos caminos: crear una skill nueva con esa
  regla como primera línea, o dejarla en la lista de notas pendientes. No la cuelgues de la skill
  que más se le parezca.
- Si la corrección es sobre cómo trabajás en general y no sobre una tarea, va en las
  instrucciones generales del usuario (instrucciones personalizadas, archivo de proyecto).

## 3. Escribí la regla

Leé la skill entera antes de tocarla. La regla tiene cuatro partes:

```
- <Qué hacer, en imperativo>. <El porqué, en una línea>.
  (<fecha>, el usuario: «<sus palabras textuales>»)
```

- Una regla por corrección, concreta y corta. «Escribí mejor» no sirve; «los mails a clientes
  van sin signos de exclamación» sí.
- Que valga para el tipo de trabajo y no para el caso puntual. Si el usuario corrigió el
  presupuesto de un cliente, la regla habla de los presupuestos.
- El porqué es el motivo que dio el usuario. Si no dio ninguno, preguntalo o dejalo afuera. No
  lo inventes.
- Las comillas llevan lo que dijo, sin mejorarlo.

## 4. Ubicala sin contradecir lo que ya está

- Va en la sección que trata ese paso o en la de reglas. Si ninguna encaja, sumá una línea a la
  sección de reglas o a `## Evitar`. No crees una sección nueva por una regla.
- Si ya está escrita y se rompió igual, no la dupliques: hacela más clara o subila de lugar.
- Si choca con una regla anterior, no elijas vos. Mostrá las dos, una debajo de la otra, y
  preguntá cuál vale. La que pierde se borra o se reemplaza: no quedan las dos.
- Si la corrección cambia cuándo se usa la skill, el cambio va en la `description`.

## 5. Mostrá el cambio antes de guardarlo

Mostrá siempre la propuesta y esperá el visto bueno:

```
Skill: <nombre>
Sección: <dónde va>
Agrego: <la regla completa>
Reemplaza a: <la línea anterior, o «nada»>
```

- Con acceso a los archivos (Claude Code, Codex): cuando el usuario aprueba, editá el archivo de
  la skill y confirmá con la línea que quedó escrita.
- Sin acceso a los archivos (Claude.ai, ChatGPT, Gemini): entregá el texto de la regla listo
  para pegar y decí en qué sección va. Si el usuario pega la skill completa, devolvela entera
  con el cambio hecho.

## Anotar para después

Si el usuario dice «anotalo para después», o están en medio de otra tarea y frenar corta el
hilo, no toques la skill. Sumá una línea a la lista de notas pendientes:

```
- <fecha> · <skill> · «<lo que dijo>» · <contexto mínimo para entenderlo solo>
```

- Con archivos: la lista vive en `notas-pendientes.md`, junto a las skills.
- Sin archivos: mostrá la lista actualizada al final de la respuesta para que el usuario la
  guarde, y pedísela al empezar otra conversación.
- «Qué notas hay pendientes»: mostralas agrupadas por skill.
- «Aplicá las notas de <skill>»: pasá cada una por los pasos 3 a 5, mostrá todos los cambios
  juntos y borrá de la lista sólo las que quedaron guardadas. Si dos notas se contradicen,
  preguntá cuál vale.

## Ejemplo

El usuario tiene una skill `presupuestos` y responde: «Otra vez pusiste el total sin IVA. Ya te
lo dije, a mis clientes siempre les paso el precio final».

```
Skill: presupuestos
Sección: Formato del presupuesto
Agrego: - Mostrá el total con IVA incluido. Los clientes son particulares y comparan el
  precio final. (12/03, el usuario: «a mis clientes siempre les paso el precio final»)
Reemplaza a: «Detallá el subtotal y el total»
```

## Evitar

- No escribas una regla que el usuario no dijo ni confirmó. Si vos notás un patrón, proponelo y
  esperá la respuesta.
- No reescribas secciones, no cambies el tono de la skill ni toques otras skills de paso.
- No conviertas en regla un pedido de una sola vez.
- No guardes nada sin mostrarlo antes.
