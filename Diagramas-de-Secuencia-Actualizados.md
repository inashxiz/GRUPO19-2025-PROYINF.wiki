## 1. HU008: Simulación con Recomendación
Tras iniciar sesión, si el cliente entra a la vista de simulación de créditos, se gatilla el proceso de cálculo de crédito sugerido. Primero, se van a recolectar los datos del historial financiero del cliente, en caso de no encontrarlos, el cálculo se interrumpe y se solicita al cliente ingresar sus datos financieros. Si los datos financieros del cliente existen en la base de datos, se calcula el crédito más conveniente a solicitar en base al historial y se retorna el resultado al cliente.

<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/cb53943f-c961-4baf-91ef-38160d834daf" />


## 2. HU009: Subida de Documentos
Al momento de subir archivos, se verifica que estos estén en formato PDF. De ser así, se guardan en la base de datos para su posterior uso. En caso contrario, se devuelve un mensaje de error al usuario.
<img width="1593" height="984" alt="image" src="https://github.com/user-attachments/assets/ef397fe8-dcf1-470f-9f59-b070dcd8aa12" />

## 3. HU010: Verificación de Autenticidad de Documentos
Cuando un documento es guardado en la base de datos, se gatilla el proceso de verificación, en el que se hace un chequeo de los datos del documento para determinar si son verídicos o no. En caso de serlo, se marca el documento en la base de datos como "válido" y se devuelve al administrador de documentos un visto bueno. En caso contrario, se marca el documento en la base de datos como "inválido" y se devuelve al administrador de documentos el rechazo del documento.
<p align="center">
<img width="665" height="543" alt="image" src="https://github.com/user-attachments/assets/9890428a-c77e-4b0d-ab7b-b198f74443f9"/>
</p>

## 4. HU011: Modificación de Crédito Sugerido
Cuando el cliente modifica algún parámetro del crédito sugerido en la simulación, se verifica si la modificación es válida considerando los datos financieros del cliente, es decir, si dicha modificación es asequible o no. En caso de serlo, se recalcula el nuevo crédito sugerido considerando la modificación y se le retorna el cliente. En caso contrario, se notifica al cliente que su modificación fue rechazada.

<img width="1176" height="721" alt="image" src="https://github.com/user-attachments/assets/b9cbd01d-31ff-46e5-870c-84f816993614" />

## 5. HU012: Extracción de Datos
Cuando un documento válido es proporcionado, se realiza el proceso de extracción de datos. Si todos los datos fueron extraídos correctamente, se guardan en la base de datos y el proceso finaliza. Si faltan datos o no es posible extraerlos del documento, se requiere que el usuario los introduzca manualmente.
<img width="1237" height="949" alt="image" src="https://github.com/user-attachments/assets/f555eadf-f1c9-4e2b-8aee-dd8c2cf42cc1" />
