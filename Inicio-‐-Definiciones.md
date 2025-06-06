# ¿Qué es FHIR? 

**FHIR** _(Fast Healthcare Interoperability Resources)_ es un estándar desarrollado por **HL7** para el intercambio de información en salud.
Permite que distintos sistemas (hospitales, laboratorios, organismos públicos, etc.) puedan compartir datos de forma segura, rápida y comprensible entre sí, utilizando tecnología moderna basada en la web.

# ¿Qué son los recursos en FHIR?
Los recursos son las piezas básicas de información en **FHIR**.
Cada recurso representa una entidad concreta, como un paciente, un profesional, una receta médica, etc.
Están definidos con una estructura estandarizada, lo que facilita su interpretación y reutilización entre sistemas distintos.

# Ejemplos de recursos FHIR

### Recurso **Practitioner** (Profesional de la salud) ([Ir a detalle](https://github.com/andes/andes-fhir-server/wiki/RECURSO:-Practitioner))

Ejemplo:
Un sistema de validación consulta el recurso **Practitioner** para verificar que un profesional esté registrado y habilitado para ejercer.
```javascript
{
  "resourceType": "Practitioner"
  "id": "123",
  "name": [{ "family": "Gómez", "given": ["Laura"] }],
  "identifier": [{ "system": "http://example.org/matricula", "value": "1615" }],
  "qualification": [{ "code": { "text": "Médica Clínica" } }]
}`
```
### Recurso Patient (Paciente) ([Ir a detalle](https://github.com/andes/andes-fhir-server/wiki/RECURSO:-Practitioner))

Ejemplo de uso:
Un hospital registra un nuevo paciente con sus datos básicos para iniciar una historia de salud.
```javascript
{
  "resourceType": "Patient",
  "id": "456",
  "name": [{ "family": "Pérez", "given": ["Carlos"] }],
  "gender": "male",
  "birthDate": "1980-02-14",
  "identifier": [{ "system": "http://example.org/dni", "value": "30123456" }]
}
```

# node-fhir-server-core
node-fhir-server-core es una herramienta de desarrollo basada en Node.js que permite implementar un servidor FHIR personalizado.
* Soporta el estándar FHIR RESTful API
* Permite definir y extender recursos (perfiles) según las necesidades del proyecto
* Incluye funcionalidades de autenticación, seguridad y validación
* Es modular y extensible, ideal para proyectos que requieren control sobre la lógica y estructura de los servicios FHIR
* Proyecto open source disponible en: [https://github.com/bluehalo/node-fhir-server-core](https://github.com/bluehalo/node-fhir-server-core)

