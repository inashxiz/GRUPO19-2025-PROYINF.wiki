 * Para la prueba de cargas hacia endpoints, se utilizó la versión de apache-jmeter-5.6.3. En caso de querer realizar las pruebas se debe logear en la página e inspeccionando (F12) deberá irse a "Red". Le hace click a cualquier post y deberá copiar la cookie que aparece junto a connect.sid. Luego deberá abrir Crear Usuarios.jmx y cambiar en HTTP Header Manager la cookie guardada de la página por la que se encuentra en "Value".

### **Prueba de Carga** | 001
| Campo | Detalle |
| :--- | :--- |
| **Endpoint** | `/simulation`|
| **Descripción del test** | Verificar el comportamiento del sistema bajo una carga normal de 50 usuarios que simulen el uso del endpoint /simulation|
|**Parámetros de Carga Utilizados** |{ "users": 50, "seconds": 30 }|
| **Datos de Usuario** |  { "rut": 12345678-9, "monto": 1500000, "renta": 800000, "cuotas": 24, "fecha_primer_pago": 01/08/2025}|
| **Resultados esperados** | Código de estado 200 OK. Un tiempo de respuesta promedio menor a 1 segundo |
|**Resultados Obtenidos** | Código 200 en todas las simulaciones. El tiempo de respuesta promedio fue de 277 ms y el de mayor fue de 2433 ms. Al ser pocos datos los utilizados, es normal que el tiempo de respuesta promedio sea el esperado.|
<img width="640" height="360" alt="Graph Plan de Prueba 1" src="https://github.com/user-attachments/assets/fc49107e-c8cd-46ca-a835-5d71167935de" />

### **Prueba de Carga** | 002
| Campo | Detalle |
| :--- | :--- |
| **Endpoint** | `/simulation`|
| **Descripción del test** | Verificar el comportamiento del sistema bajo una carga alta de 1000 usuarios que simulen el uso del endpoint /simulation|
|**Parametros de Carga Utilizados** |{ "users": 1000, "seconds": 30 }|
| **Datos de Usuario** |  { "rut": 12345678-9, "monto": 1500000, "renta": 800000, "cuotas": 24, "fecha_primer_pago": 01/08/2025}|
| **Resultados esperados** | Código de estado 200 OK. Se espera un peor rendimiento de los datos, teniendo mayores cantidad picos de altura de respuesta. |
|**Resultados Obtenidos** | Código 200 en todas las simulaciones. El rendimiento de los datos fue mejor, teniendo menores cantidad de tiempo de respuesta. Este curioso resultado indica que el sistema no tiene un cuello de botella que lo haga inestable, haciéndolo independiente de la cantidad de simulaciones que son inyectadas en el endpoint /simulation|
<img width="640" height="360" alt="Graph Plan de Prueba 2" src="https://github.com/user-attachments/assets/3f847396-d932-4a20-b2c7-57cd2c42d6ea" />


### **Prueba de Carga** | 003
| Campo | Detalle |
| :--- | :--- |
| **Endpoint** | `/creditinfo`|
| **Descripción del test** | Verificar el comportamiento del sistema al procesar subidas simultáneas de archivos PDF por parte de 30 usuarios que simulen el uso del endpoint /simulation|
|**Parametros de Carga Utilizados** |{ "users": 30, "seconds": 30 }|
| **Datos de Usuario** |  { "sueldo": 1500000, "antiguedad": 5, "deudas": 200000, "liquidacion": ***dato en pdf***, "cotizaciones": ***dato en pdf***, "carnet": ***dato en pdf***}|
| **Resultados esperados** | Código de estado 200 OK. Un tiempo de respuesta promedio menor a 2 segundo (dado que subida de PDF es más pesado que un POST  de un form).|
|**Resultados Obtenidos** | Código 200 en todas las simulaciones. El tiempo de respuesta promedio fue de 197 ms y el de mayor fue de 2693ms. El sistema pudo procesar correctamente todos los datos pero con un mayor tiempo promedio que los 2 casos anteriores, debido a como se dijo anteriormente, los archivos PDF son más complicados de subir.
<img width="640" height="360" alt="Graph Plan de Prueba 3" src="https://github.com/user-attachments/assets/126229f5-5e9f-47bc-b742-ac095374dafc" />


# Observación:
- El sistema pudo dar una respuesta de OK para todos los casos y soportar tanto cargas leves como altas de simulaciones simultaneas, incluyendo subida de archivos PDF. También se puede notar que en todos los gráficos hay un dato muy alto al inicio, esto es debido a que el servidor no está preparado para recibir respuestas, haciéndolo inestable, pero una vez ocurre la primera solicitud el sistema ya puede recibir de una manera más simple y sobretodo estable el resto de solicitudes. El archivo de pruebas junto a los datos e imágenes se encuentran de forma más detallada en la carpeta /loadtests