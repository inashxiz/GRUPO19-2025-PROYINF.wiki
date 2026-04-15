## 1. HU008: Simulación con Recomendación
Tras iniciar sesión, si el cliente entra a la vista de simulación de créditos, se gatilla el proceso de cálculo de crédito sugerido. Primero, se van a recolectar los datos del historial financiero del cliente, en caso de no encontrarlos, el cálculo se interrumpe y se solicita al cliente ingresar sus datos financieros. Si los datos financieros del cliente existen en la base de datos, se calcula el crédito más conveniente a solicitar en base al historial y se retorna el resultado al cliente.

<img width="1200" height="700" alt="image" src="https://github.com/user-attachments/assets/cb53943f-c961-4baf-91ef-38160d834daf" />


## 2. HU009: Subida de Documentos

## 3. HU010: Verificación de Autenticidad de Documentos
Cuando un documento es guardado en la base de datos, se gatilla el proceso de verificación, en el que se hace un chequeo de los datos del documento para determinar si son verídicos o no. En caso de serlo, se marca el documento en la base de datos como "válido" y se devuelve al administrador de documentos un visto bueno. En caso contrario, se marca el documento en la base de datos como "inválido" y se devuelve al administrador de documentos el rechazo del documento.
<p align="center">
<img width="665" height="543" alt="image" src="https://github.com/user-attachments/assets/9890428a-c77e-4b0d-ab7b-b198f74443f9"/>
</p>

## 4. HU011: Modificación de Crédito Sugerido

## 5. HU012: Extracción de Datos