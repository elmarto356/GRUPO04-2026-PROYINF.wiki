## Historias de Usuario

### HU 1: Sugerencia condiciones optimas
* Decisión: Modificar.
* Justificación: Esta historia de usuario sí fue abordada en el Hito 3 mediante las pruebas unitarias asociadas al endpoint POST /api/simulations, específicamente test_cuota_optima y test_cuota_riesgosa, ambas con resultado OK. Por lo tanto, la funcionalidad base se mantiene como válida. Sin embargo, en la evaluación de arquitectura del Hito 4 se identificó que la regla de negocio del 25% del sueldo líquido está acoplada directamente a la lógica del backend, lo que puede dificultar futuros cambios en las políticas de crédito del banco.

Por tanto, se conserva la HU, pero se modifica para que las reglas de negocio asociadas a la sugerencia de monto, plazo y riesgo sean configurables o estén separadas de la lógica principal del backend, evitando modificar código fuente cada vez que cambien las condiciones comerciales.

### HU 2: Captura digital de documentos
* Decisión: Modificar.
* Justificación: Esta historia de usuario fue abordada en el Hito 3 mediante las pruebas unitarias del endpoint POST /api/ocr, donde se validó una imagen válida y un formato inválido, ambos con resultado OK. Esto demuestra que la funcionalidad base de carga y procesamiento de documentos está implementada. 
Sin embargo, en la evaluación de arquitectura del Hito 4 se identificaron concerns relacionados con la confiabilidad y exactitud de la extracción automática, además de la seguridad y privacidad de los documentos procesados. Actualmente el OCR permite extraer datos básicos, pero todavía requiere validación posterior y manejo cuidadoso de archivos temporales.

Por tanto, se conserva la HU, pero se modifica para incorporar explícitamente validación de datos extraídos, manejo de errores cuando el OCR no logre leer información completa y medidas de seguridad sobre los archivos procesados, como evitar mantener documentos temporales innecesarios después de la extracción.

### HU 3: Validación y completado manual de datos faltantes
* Decisión: Modificar.
* Justificación: Esta historia de usuario no fue abordada directamente en las pruebas del Hito 3, pero se vuelve necesaria a partir de los resultados y riesgos identificados en la HU 2. La evaluación de arquitectura indica que la extracción automática mediante OCR puede entregar datos incompletos o incorrectos, por lo que debe existir una etapa posterior donde el cliente pueda revisar y corregir manualmente la información antes de continuar con la solicitud. Sin esta HU, el sistema dependería demasiado de que el OCR funcione correctamente en todos los casos.

Por tanto, se conserva la HU, pero se modifica para reforzar su rol como mecanismo de validación posterior al OCR. La HU debe asegurar que los datos editados manualmente por el cliente tengan prioridad sobre los valores detectados automáticamente y que no se pueda continuar si existen campos obligatorios incompletos.

### HU 4: Generacion de carpeta digital
* Decisión: Mantener (sin cambios).
* Justificación: Esta historia de usuario no fue abordada en el Hito 3 ni en iteraciones anteriores debido a la baja prioridad establecida con los Story points. El equipo decidió enfocarse en HU 1, HU 2 y HU 5, dejando a la HU 4 para desarrollo posterior. Los resultados de las pruebas del Hito 3 no aplican, y la evaluación de arquitectura (concern 2) solo añade requisitos de seguridad que se considerarán al momento de implementar la carpeta digital, pero no alteran como tal a la HU. Por tanto, se conserva en su versión original sin modificaciones.

### HU 5: Notificaciones datos faltantes
* Decisión: Mantener.
* Justificación: Esta historia de usuario posee una estimación de 5 Story Points, lo que la ubica en una complejidad media asociada a lógica de validación, estados de respuesta y retroalimentación al usuario. No fue probada directamente en el Hito 3, pero se relaciona con HU 2 y HU 3 porque informa al cliente cuando existen datos que no pudieron ser leídos correctamente. Aun así, los concerns definidos en el Hito 4 no obligan a modificar esta HU, ya que su formulación original ya considera mostrar advertencias cuando un dato no pueda ser procesado y mostrar validación exitosa cuando todos los datos sean extraídos correctamente.

Por tanto, se conserva en su versión original sin modificaciones. La HU sigue siendo relevante como apoyo al flujo de OCR y corrección manual, pero no requiere cambios directos porque sus criterios de aceptación ya responden al riesgo de datos faltantes o lectura incompleta.

