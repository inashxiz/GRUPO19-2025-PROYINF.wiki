# Docuseal
-API REST de código abierto para implementar firmas digitales.

### Requisitos
- Cuenta de Docuseal
- Llave API (solo para usos de testeo en nuestro caso, con el plan gratis)

### Instalación 
para Javascript/Node.js (nuestra implementación):
npm install @docuseal/api

### Configurar la autenticación
`const docuseal = require("@docuseal/api");
 docuseal.configure({ key: "your_api_key_here" });` //llave obtenida en los requisitos

## Core Concepts

 ### Plantillas
- documentos pre-diseñados con campos pre definidos para firmar 
- Creadas a través de la API o la página web
- Reutilizable
- Incluye roles 

### Entregas
- Petición de firma individual basada en una plantilla
- Puede tener uno o muchos remitentes  
- Cuenta con un ID único
- Cuenta con varios estados de entrega (Pendiente, completada, rechadaza, expirada)

### Remitentes 
- Individuos que deben firmar o llenar el documento
- Identificados por email o número de teléfono
- Asignados a roles específicos en la plantilla
- Pueden tener campos pre-llenados

## API Endpoints

### Crear entrega a partir de una plantilla

POST https://api.docuseal.com/submissions
- Endpoint principal para crear solicitudes de firma. Al hacer esta llamada, Docuseal:
1. Crea una nueva instancia de petición de firma en base a una plantilla existente.
2. Crea un link único para que la persona firme (o múltiples links, uno por cada persona, en caso de requerir múltiples firmas).
3. Envía una notificación via email/SMS a cada persona que deba firmar el documento.
4. Retorna los detalles de la petición, incluyendo una ID que permite rastrear la misma.

#### Parámetros:
* template_id (entero): ID de la plantilla a utilizar.
  - Las plantillas pueden ser creadas desde el sitio, o consultadas utilizando GET /templates para ver todas las plantillas disponibles actualmente.  

* submitters(array): Lista de personas que deben firmar el documento.
  - Mínimo de 1, máximo depende de la plantilla utilizada. (en nuestro caso, siempre será 1)
* Cada submitter tiene:
* role (string): Debe coincidir con un rol en la plantilla
- Case-sensitive. Debe ser un match exacto.
* email (string)

* phone (string, opcional)
- Puede usarse en lugar del correo si send_sms == true
* name (string, opcional):
- Si no se provee, Docuseal pedirá al remitente ingresarlo.
*fields (array, opcional): Campos pre-llenados para este remitente.
* Cada field contiene:
- name: nombre del campo
- default_value: Valor que tomará el campo
- readonly (bool): Hace que el campo no sea editable

#### Respuesta
Devuelve un objeto **submission** con:
* id
* status
* submitters
* template_id
* timestamps

### Listar submissions
GET https://api.docuseal.com/submissions

### Obtener detalles
GET https://api.docuseal.com/submissions/{id}

### Documentos de la entrega
GET https://api.docuseal.com/submissions/{id}/documents

### Listar plantillas
GET https://api.docuseal.com/templates

### Obtener plantillas
GET https://api.docuseal.com/templates/{id}

### Archivar una plantilla 
DELETE https://api.docuseal.com/templates/{id}

### Crear plantilla a partir de un documento
POST https://api.docuseal.com/templates/<documentType>
donde documentType puede ser:
* pdf
* docx
* html

#### Parámetros
* name
* documents
* fields

### Listar remitentes
GET https://api.docuseal.com/submitters

#### Obtener un remitente
GET https://api.docuseal.com/submitters/{id}

#### Actualizar un remitente
PUT https://api.docuseal.com/submitters/{id}

## Ejemplo de solicitud de firma:
`const docuseal = require("@docuseal/api");`
`docuseal.configure({ key: "API_KEY" }); //ya hecho en los primeros pasos`

`const submission = await docuseal.createSubmission({`
  `template_id: 1000001,`
  `send_email: true,`
  `submitters: [`
    `{`
      `role: "First Party",`
      `email: "john.doe@example.com"`
    `}`
  `]`
`});`

`console.log("Submission created:", submission.id);`
`console.log("Signing URL:", submission.submitters[0].url);`