# Concerns

## 1. Personalización de la oferta de Crédito de Consumo
*"El simulador debe recomendar un crédito de consumo óptimo: con monto, plazo y cuotas ajustados según los antecedentes financieros y datos ingresados por el usuario."*

Este concern tiene un impacto directo en atributos como modificabilidad e interoperabilidad, puesto que la arquitectura debe permitir modificar reglas de scoring, tarifas y modelos predictivos sin tener que rehacer el sistema completo, además de que debe ser capar de integrarse con fuentes internas o externas para la extracción de datos financieros cruciales para realizar la oferta personalizada.

Nuestro proyecto ya considera reglas de admisibilidad, evaluación de riesgo, scoring y tarifas. Pero de todas formas se recomienda asegurar la modularización de cada sistema de modo que sean fácilemente modificables, es decir, separar claramente:
- Sistema de reglas de negocio
- Sistema de scoring y evaluación de riesgo
- Servicio de simulación

# Trade-Offs

| Decisión arquitectónica | Beneficio | Trade-off |
|-------------------------|-----------|-----------|
| Modelos de scoring | Oferta personalizada | Sesgos, errores de aprobación |
| Microservicios | Escalabilidad y modificabilidad | Mayor complejidad operacional/desarrollo |
| Uso de servicios externos (DICOM, firma, biometría, pagos) | Evitar implementar software que no es de nuestra especialidad | Dependencia de terceros, riesgo de indisponibilidad |