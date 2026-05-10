# Hito 3 - Pruebas Unitarias

## Resultados de las pruebas

| Numero | HU | Endpoint | Prueba | Resultado |
|--------|----|----------|--------|-----------|
| 1 | HU-02 | POST /api/ocr | test_imagen_valida | OK |
| 2 | HU-02 | POST /api/ocr | test_formato_invalido | OK |
| 3 | HU-01 | POST /api/simulations | test_cuota_optima | OK |
| 4 | HU-01 | POST /api/simulations | test_cuota_riesgosa | OK |

## Tabla 1: test_imagen_valida

| Elemento | Descripción |
|----------|-------------|
| HU asociada | HU-02 (Captura digital de documentos) |
| Post-it asociado | P-05 (Captura digital de los documentos) |
| Endpoint | POST /api/ocr |
| Clase de equivalencia | Valida (Imagen en formato JPG) |
| Input | Archivo liquidacion_test.jpg |
| Contexto de ejecución | Usuario sube una imagen clara de su liquidación de sueldo |
| Salida esperada | RUT y Monto Liquido extraídos correctamente |
| Resultado obtenido | OK |

## Tabla 2: test_formato_invalido

| Elemento | Descripción |
|----------|-------------|
| HU asociada | HU-02 (Captura digital de documentos) |
| Post-it asociado | P-05 (Captura digital de los documentos) |
| Endpoint | POST /api/ocr |
| Clase de equivalencia | Invalida (Formato de archivo no permitido) |
| Valor frontera | Archivo TXT |
| Input | Archivo .txt |
| Contexto de ejecución | Usuario intenta subir un archivo en formato no soportado |
| Salida esperada | mensaje de error indicando formato inválido |
| Resultado obtenido | OK |

## Tabla 3: test_cuota_optima

| Elemento | Descripción |
|----------|-------------|
| HU asociada | HU-01 (Sugerencia condiciones optimas) |
| Post-it asociado | P-07 (Simulación estándar) |
| Endpoint | POST /api/simulations |
| Clase de equivalencia | Valida (Cuota dentro del limite recomendado) |
| Regla de negocio | La cuota no debe superar el 25% del sueldo |
| Input | amount=500000, months=60, income=1000000 |
| Contexto de ejecución | Usuario simula un préstamo con cuota menor o igual al 25 por ciento de su sueldo |
| Salida esperada | esOptimo igual a true |
| Resultado obtenido | OK |

## Tabla 4: test_cuota_riesgosa

| Elemento | Descripción |
|----------|-------------|
| HU asociada | HU-01 (Sugerencia condiciones optimas) |
| Post-it asociado | P-07 (Simulación estándar) |
| Endpoint | POST /api/simulations |
| Clase de equivalencia | Invalida (Cuota por encima del límite recomendado) |
| Valor frontera | Cuota que supera el 25% del sueldo |
| Input | amount=5000000, months=6, income=500000 |
| Contexto de ejecucion | Usuario simula un prestamo con cuota superior al 25 por ciento de su sueldo |
| Salida esperada | esOptimo igual a false con alerta |
| Resultado obtenido | OK |

