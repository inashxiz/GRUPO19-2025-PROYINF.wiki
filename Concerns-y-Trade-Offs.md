# Concerns

## 1. Personalización de la oferta de Crédito de Consumo
*"El simulador debe recomendar un crédito de consumo óptimo: con monto, plazo y cuotas ajustados según los antecedentes financieros y datos ingresados por el usuario."*

Este concern tiene un impacto directo en atributos como modificabilidad e interoperabilidad, puesto que la arquitectura debe permitir modificar reglas de scoring, tarifas y modelos predictivos sin tener que rehacer el sistema completo, además de que debe ser capar de integrarse con fuentes internas o externas para la extracción de datos financieros cruciales para realizar la oferta personalizada.

Nuestro proyecto ya considera reglas de admisibilidad, evaluación de riesgo, scoring y tarifas. Pero de todas formas se recomienda asegurar la modularización de cada sistema de modo que sean fácilemente modificables, es decir, separar claramente:
- Sistema de reglas de negocio
- Sistema de scoring y evaluación de riesgo
- Servicio de simulación

## 2. Interoperabilidad
*El sistema debe integrarse con:
- DICOM/Equifax
- Firma digital
- Biometría facial
- Clave única
- Webpay*

Este concern tiene un impacto directo en la experiencia completa del usuario, ya que una parte considerable del proceso depende de la operabiliad de servicios externos al nuestro. Dentro del proyecto se identifican integracioes con servicios como DICOM o equifax para la evaluación financiera, validación de identidad, Clave única, etc, que deben estar disponibles a lo largo del proceso completo para asegurar la usabilidad del sistema.

Debido a esto, es recomendable separar las integraciones de servicios externos del resto de lógica de negocios, mediante componentes que actuen específicamente como intermediarios entre la aplicación y los servicios de terceros. De esta manera, si un proveedor de servicios deja de estar disponible, el impacto sobre el resto del sistema es mínimo. Es decir, es recomendable separar claramente todas las componentes de nuestro servicio que sean dependientes de otros servicios o APIs externas.

## 3. Automatización
*El sistema debe ser capaz de capturar y extraer automáticamente información de los documentos subidos a la plataforma*

Este concern tiene un impacto en la confiabilidad del sistema desde el punto de vista del usuario, ya que es necesario encontrar un punto medio en el cual el sistema es lo suficientemente rápido como para darle una experiencia fluida a la persona, pero al mismo tiempo, lo suficientemente robusto como para evitar que cometa errores, lo cual daría pie a la necesidad de un sistema manual para corregir estos errores, sobre todo en casos en los cuales la calidad de los documentos no sea la apropiada para realizar una correcta captura automática de datos.

Para minimizar errores y facilitar mejoras futuras al sistema, se recomienda desacoplar el proceso de subida de documentos y captura de datos, de manera que sea posible mejorar o reemplazar tecnologías de captura sin afectar el flujo del proceso.


# Trade-Offs

| Decisión arquitectónica | Beneficio | Trade-off |
|-------------------------|-----------|-----------|
| Modelos de scoring | Oferta personalizada | Sesgos, errores de aprobación |
| Microservicios | Escalabilidad y modificabilidad | Mayor complejidad operacional/desarrollo |
| Uso de servicios externos (DICOM, firma, biometría, pagos) | Evitar implementar software que no es de nuestra especialidad | Dependencia de terceros, riesgo de indisponibilidad |
| Complejidad del sistema | Experiencia de usuario más simple | Menos información para la evaluación |
| Automatización de captura de datos | Mayor fluidez y rapidez para el usuario | Riesgo de datos erroneos y necesidad de intervención manual |