# Validación de cantidades

Pick List solo acepta cantidades de productos escritas como enteros sin separadores. Los campos de cantidad como `1`, `15` y `100` se aceptan; expresiones fraccionarias como `1,5`, `2.5` y `0,25` hacen que se rechace el documento completo. El error identifica el nombre del PDF, la descripción del producto y el texto de cantidad detectado.

Los separadores no se reinterpretan como separadores de miles. Por eso un valor como `1.000` es ambiguo y se rechaza; el sistema no decide si representa uno o mil. Se requiere que el emisor proporcione una cantidad entera sin puntuación. Los números que aparecen únicamente en la descripción, por ejemplo `JABON 1,5 LTS` con cantidad `2`, no se consideran cantidad.

La validación compartida se ejecuta durante la extracción, antes de que la aplicación publique los resultados del documento. Si falla un documento de un lote, sus productos y resumen no se publican; los documentos válidos del mismo lote y los datos confirmados previamente permanecen disponibles.
