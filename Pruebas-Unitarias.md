## ENDPOINT SIMULATION

### **Caso de uso** | 001
| Campo | Detalle |
| :--- | :--- |
| **Endpoint** | `/simulation`|
| **Descripción del test** | Verificar la aceptación del recalculo para el monto mínimo permitido para la solicitud de préstamo.|
| **Pre - condiciones** | Usuario autenticado con sesión activa y RUT registrado en base de datos e información financier disponible en la base de datos. El servidor debe tener cargada la lógica de scoring, la cual aprueba la simulación al calcular un scoring mayor a 50. Parámetros mínimos definidos en la lógica del sistema.|
| **Pasos del test** | Acceder al endpoint /simulation mediante una petición POST. Luego, enviar el formulario con un valor de monto en el límite inferior permitido.|
| **Datos de entrada** |  { "monto": 1500000, "cuotas": 30 }|
| **Resultados esperados** | Código de estado 200 OK. La respuesta debe renderizar la vista de resultados con el cálculo del préstamo aplicado. |
| **HU Vinculada** | Las HU que son trabajadas son la 008 y la 011. |


### **Caso de uso** | 002
| Campo | Detalle |
| :--- | :--- |
| **Caso de uso** | 002 |
| **Endpoint** | `/simulation`|
| **Descripción del test** | Verificar el comportamiento del recalculo del crédito ante un monto solicitado que supera el límite máximo de crédito.|
| **Pre - condiciones** | Usuario autenticado con sesión activa y RUT registrado en base de datos e información financier disponible en la base de datos. El servidor debe tener cargada la lógica de scoring, la cual rechaza la simulación al calcular un scoring menor a 50. Parámetros máximos definidos en la lógica del sistema.|
| **Pasos del test** | Acceder al endpoint /simulation mediante una petición POST. Luego, enviar el formulario con un valor de monto desproporcionado que exceda la pólitica de crédito permitido.|
| **Datos de entrada** |  { "monto": 999999999999, "cuotas": 30 }|
| **Resultados esperados** | El sistema debe rechazar la solicitud. Código de estado 400, mostrando un mensaje de "Monto excede el máximo permitido". |
| **Post-condiciones** | El sistema interrumpe el flujo de cálculo financiero. Se mantiene la integridad de la sesión sin generar registros de simulación erróneos. El usuario visualiza un mensaje de advertencia sobre el límite máximo excedido.|

Tiempo empleado: 4 Hrs aprox.

### ENDPOINT CREDITINFO

### **Caso de uso** | 003
| Campo | Detalle |
| :--- | :--- |
| **Caso de uso** | 003 |
| **Endpoint** | `/credit-info`|
| **Descripción del test** |Verificar que el sistema pueda cargar los datos del usuario autentificado y que tales datos se encuentren en el formato PDF |
| **Pre - condiciones** | Usuario registrado en la tabla users. Sesión iniciada exitosamente. Existencia de registros asociados al RUT del usuario en la tabla documento.|
| **Pasos del test** | Acceder al endpoint /credit-info POST. Luego enviar el formulario con el formato que se solicite revisar |
| **Datos de entrada** | {"liquidacion": liquidacion.pdf, "cotizacion": cotizacion.pdf, "carnet": carnet.pdf, "rut": rut usuario autentificado}|
| **Resultados esperados** | El sistema debe aceptar únicamente archivos PDF. Si se detecta un archivo distinto a PDF, el sistema debe rechazarlo o reportar error de validación.|
| **Post-condiciones** |  |


### **Caso de uso** | 004
| Campo | Detalle |
| :--- | :--- |
| **Caso de uso** | 004 |
| **Endpoint** | `/credit-info`|
| **Descripción del test** | Verificar que los documentos asociados al usuario autenticado se encuentren registrados correctamente en la base de datos. |
| **Pre - condiciones** | Usuario registrado en la tabla users. Sesión iniciada exitosamente. Existencia de registros asociados al RUT del usuario en la tabla documento.|
| **Pasos del test** | Consultar a la base de datos sobre la tabla documento utilizando el RUT del usuario autenticado y recuperar los tipos de documentos almacenados. |
| **Datos de entrada** | RUT del usuario que se está probando. |
| **Resultados esperados** | El sistema debe contener registros para los documentos liquidacion, cotizaciones y carnet asociados al usuario.|
| **Post-condiciones** | |

Tiempo empleado: 3 Hrs Aprox.