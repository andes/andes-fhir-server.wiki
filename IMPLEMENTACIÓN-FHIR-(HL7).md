## IMPLEMENTACIÓN FHIR (HL7)
Se trata de una interfaz para la implementación del estándar FHIR (V4.0.0) usando [@asymmetrik/node-fhir-server-core](https://github.com/Asymmetrik/node-fhir-server-core#profiles).

### ¿Qué es FHIR?
Los recursos de interoperabilidad para atención médica rápida (FHIR) (https://www.hl7.org/fhir/) son un estándar de datos de atención médica con una interfaz de programación de aplicaciones (API) para representar e intercambiar registros de salud electrónicos (HCE). 

### RECURSO: **Practitioner** (Doc: [https://www.hl7.org/fhir/practitioner.html](https://www.hl7.org/fhir/practitioner.html))

#### URL: https://fhir.andes.gob.ar/4_0_0/practitioner/ 
#### METODO: GET

#### Parámetros para filtrar una consulta por practitioner
<google-sheets-html-origin>

Nombre | Tipo | Descripción |  
-- | -- | -- | --
active | boolean | Si el registro del profesional esta activo |  
family | string | Una porción del apellido |  
given | string | Una porción del nombre |  
identifier | token | Identificador del profesional según token | Descripción
  |   | `andes.gob.ar`\|_id_ | Id del registro del profesional
  |   | `andes.gob.ar/matriculaciones`\|_numeroMatricula@codigoProfesion_ | Número de matrícula seguido de '@' y luego código de profesión (Ambos datos para profesión de grado)
  |   | `https://seti.afip.gob.ar/padron-puc-constancia-internet/ConsultaConstanciaAction.do`\|_cuil_ | Cuit del profesional
  |   | `http://www.renaper.gob.ar`\|_documento_ | Documento del profesional
  |   | \|_documento_ | Documento del profesional
</google-sheets-html-origin>

#### Ejemplos de uso
* https://fhir.andes.gob.ar/4_0_0/practitioner/?active=false&identifier=http://www.renaper.gob.ar|99999999
* https://fhir.andes.gob.ar/4_0_0/practitioner/?active=false&identifier=andes.gob.ar/matriculaciones|101010@1

Observaciones: Requiere enviar un JWT Token en los "Headers" de la solicitud.


#### Ejemplo de resultado
``