## Consultas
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
  |   | `http://www.renaper.gob.ar/dni`\|_documento_ | Documento del profesional
  |   | \|_documento_ | Documento del profesional
</google-sheets-html-origin>