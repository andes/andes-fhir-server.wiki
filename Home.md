## Consultas


### URL: https://fhir.andes.gob.ar/4_0_0/practitioner/ 
### METODO: GET

### Parámetros para filtrar una consulta por practitioner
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

### Ejemplos de uso
* https://fhir.andes.gob.ar/4_0_0/practitioner/?identifier=http://www.renaper.gob.ar|1834756
* https://fhir.andes.gob.ar/4_0_0/practitioner/?identifier=andes.gob.ar/matriculaciones|101010@1

Observaciones: Requiere el uso de un JWT Token

