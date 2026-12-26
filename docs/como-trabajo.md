# Cómo trabajo

Yo decido qué se hace y por qué. Claude Code lo construye. Nada se publica sin mi permiso.

## El tablero

Uso un tablero de GitHub con seis columnas:

**Backlog → Sprint → Haciendo → Para probar → Publicado → Medido**

Una tarjeta no termina al publicarse, sino al medir si ha servido. Este tablero lo uso desde diciembre de 2026; antes trabajaba con encargos y listas de pendientes.

## Los sprints

Cada sprint tiene un solo objetivo de negocio y pocas tarjetas, en orden. Se trabaja en una a la vez. Lo que aparece por el camino se apunta como tarjeta nueva, no se añade a la que está en marcha.

## La tarjeta

Todas usan la misma plantilla: problema, outcome esperado y métrica, qué hacer, fuera de alcance, criterios de aceptación y resultado real.

Si falta el outcome, no se empieza. Un ejemplo resumido:

> **Buscador: estaciones y sitios principales antes que comercios**
>
> **Problema:** al buscar un sitio conocido pueden salir antes comercios con un nombre parecido.
>
> **Outcome:** quien busca una estación la encuentra la primera.
>
> **Métrica:** 10 de 10 búsquedas de una lista cerrada.
>
> **Fuera de alcance:** cambiar de proveedor de direcciones.
>
> **Resultado real:** pendiente.

## Pruebas

- Pruebas automáticas de las reglas importantes: precio, aprobación, pago y permisos.
- Controles antes de subir cada cambio: tipos, estilo, arquitectura y pruebas.
- Una versión previa de la web, separada de la real, con datos inventados.
- Pruebas a mano en el móvil, porque no todo se ve en las automáticas.

## Revisión humana

- Los cambios grandes empiezan con un plan que apruebo antes de que se escriba código.
- Cada cambio llega con un resumen: qué cambia, cómo se ha probado y qué debo mirar yo.
- Yo lo pruebo y yo decido si se publica.
- A los siete días reviso el resultado. Si hay pocos datos, lo digo y no saco conclusiones.
