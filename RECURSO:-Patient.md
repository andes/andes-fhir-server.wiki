## IMPLEMENTACIÓN FHIR (HL7)
Se trata de una interfaz para la implementación del estándar FHIR (V4.0.0) usando [@asymmetrik/node-fhir-server-core](https://github.com/Asymmetrik/node-fhir-server-core#profiles).

### ¿Qué es FHIR?
Los recursos de interoperabilidad para atención médica rápida (FHIR) (https://www.hl7.org/fhir/) son un estándar de datos de atención médica con una interfaz de programación de aplicaciones (API) para representar e intercambiar registros de salud electrónicos (HCE). 

### RECURSO: **Patient** Paciente ([https://build.fhir.org/patient.html](https://build.fhir.org/patient.html))
Contiene información demográfica y de identificación sobre una persona que recibe atención médica.

El servicio que actúa como fuente auténtica de datos de profesionales está accesible mediante el Portal de Integrabilidad de la Provincia del Neuquén. Es posible consultar el cátalogo disponible en el siguiente link: [Acceso Portal de Integrabilidad](https://optic.neuquen.gov.ar/integrabilidad/).

#### Parámetros para filtrar una consulta por patient

<google-sheets-html-origin>

Nombre | Tipo | Descripción |  
-- | -- | -- | --
family | string | Una porción del apellido |  
given | string | Una porción del nombre |  
identifier | token | Identificador del paciente según token
  |   | `andes.gob.ar`\;_id_ | Id del registro del paciente
  |   | `http://www.renaper.gob.ar`\;_DNI_ | DNI del paciente
  |   | \;_DNI_ | DNI del paciente
</google-sheets-html-origin>

#### Ejemplo de resultado
```javascript
[
    {
        "resourceType": "Patient",
        "identifier": [
            {
                "system": "http://www.renaper.gob.ar/dni",
                "value": "99999999"
            },
            {
                "system": "https://www.anses.gob.ar/consultas/constancia-de-cuil",
                "value": "27999999990"
            },
            {
                "system": "andes.gob.ar",
                "value": "58d91ba40bb1a96b254dc876"
            }
        ],
        "active": true,
        "name": [
            {
                "use": "official",
                "text": "MARTINA AZUL PEREZ",
                "_family": {},
                "family": [
                    "PEREZ"
                ],
                "given": [
                    "MARTINA",
                    "AZUL"
                ]
            }
        ],
        "telecom": [
            {
                "system": "phone",
                "value": "29987878787",
                "rank": 0
            }
        ],
        "gender": "female",
        "birthDate": "1985-04-21",
        "address": [
            {
                "line": [
                    "SAN MARTIN 9867"
                ],
                "city": "neuquen",
                "state": "Neuquén",
                "postalCode": "0",
                "country": "Argentina"
            }
        ],
        "maritalStatus": {
            "text": "unmarried"
        }
    }
]
```