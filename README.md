# Índice
- [Índice](#índice)
- [Introducción](#introducción)
- [1.1 Resumen ejecutivo](#11-resumen-ejecutivo)
  - [1.2 Origen de la solicitud](#12-origen-de-la-solicitud)
  - [Objetivos de la intervención pericial](#objetivos-de-la-intervención-pericial)
- [1.3 Presentación de los firmantes](#13-presentación-de-los-firmantes)
  - [1.4 Juramento](#14-juramento)
    - [1.4.1 Fundamentos del análisis](#141-fundamentos-del-análisis)
- [2. Objetivos](#2-objetivos)
- [3. Evidencia](#3-evidencia)
  - [3.1 Hallazgos por evidencia](#31-hallazgos-por-evidencia)
  - [3.2 Recepción, preservación e integridad de las evidencias](#32-recepción-preservación-e-integridad-de-las-evidencias)
  - [Verificación de integridad de las evidencias proporcionadas](#verificación-de-integridad-de-las-evidencias-proporcionadas)
- [4. Análisis](#4-análisis)
  - [4.1 Herramientas utilizadas](#41-herramientas-utilizadas)
  - [4.2 Análisis de hallazgos](#42-análisis-de-hallazgos)
    - [4.2.1 Análisis del tráfico de red del SmartHome](#421-análisis-del-tráfico-de-red-del-smarthome)
    - [4.2.2 Análisis del informe de diagnóstico del router Google OnHub](#422-análisis-del-informe-de-diagnóstico-del-router-google-onhub)
    - [4.2.3 Análisis forense del smartphone del marido](#423-análisis-forense-del-smartphone-del-marido)
    - [4.2.4 Análisis de dispositivos Bluetooth vinculados al smartphone del marido](#424-análisis-de-dispositivos-bluetooth-vinculados-al-smartphone-del-marido)
    - [4.2.5 Análisis de los audios de Amazon Echo Alexa](#425-análisis-de-los-audios-de-amazon-echo-alexa)
    - [4.2.6 Información del smartphone de la víctima](#426-información-del-smartphone-de-la-víctima)
  - [4.3 Línea temporal](#43-línea-temporal)
- [5. Conclusiones](#5-conclusiones)
  - [5.1 Conclusiones](#51-conclusiones)
  - [5.2 Firma de los peritos](#52-firma-de-los-peritos)
- [Anexos](#anexos)
  - [ANEXO X: Evidencias](#anexo-x-evidencias)
  - [ANEXO Y: Hallazgos](#anexo-y-hallazgos)

## Introducción

## 1.1 Resumen ejecutivo

El presente informe recoge el análisis forense digital realizado en relación con la investigación de un presunto homicidio ocurrido el 17 de julio de 2017 en el domicilio de la víctima. La intervención pericial tuvo como objetivo identificar, preservar y analizar las evidencias digitales presentes en la escena, así como reconstruir la secuencia temporal de los hechos mediante el estudio de dispositivos electrónicos, tráfico de red y sistemas IoT integrados en la vivienda.

Durante el análisis se examinaron diferentes fuentes de evidencia, entre ellas capturas de tráfico de red del entorno domótico, el informe de diagnóstico del router Google OnHub, el móvil del marido de la víctima, dispositivos Bluetooth vinculados y registros de actividad del asistente inteligente Amazon Echo Alexa.

El estudio del tráfico de red permitió identificar actividad domótica relevante en la vivienda, incluyendo comunicaciones HTTP y CoAP asociadas al cliente IoT `DollHouse_Secu5`, así como cambios remotos de estado ejecutados sobre recursos del sistema domótico. También se detectó que uno de los nodos IoT se encontraba accesible desde Internet y respondía a peticiones externas de descubrimiento de servicios.

Por otro lado, el análisis del router confirmó la existencia de distintas redes segmentadas dentro de la vivienda y permitió correlacionar configuraciones DNS con la actividad observada en las capturas de red. Asimismo, se identificó actividad asociada a una Smart TV basada en Raspberry Pi dentro de una franja temporal próxima a los hechos investigados.

En el móvil del marido de la víctima se localizaron aplicaciones relacionadas con control multimedia y domótica, además de registros de uso coincidentes con la ventana temporal analizada. También se identificaron múltiples dispositivos Bluetooth vinculados al terminal, entre ellos un dispositivo Amazon Echo Alexa y otros elementos del ecosistema digital del domicilio.

Especial relevancia presentan los audios y registros obtenidos del dispositivo Amazon Echo Alexa. En ellos se identificaron fragmentos de conversación compatibles con una discusión ocurrida aproximadamente a las 15:12 horas del día de los hechos, así como la presencia de una voz masculina que no coincide claramente con la del marido en el resto de grabaciones analizadas. Estos elementos introducen discrepancias respecto a la versión inicialmente aportada y aportan información relevante para la reconstrucción de la línea temporal del incidente.

En conjunto, las evidencias digitales analizadas permitieron documentar actividad tecnológica significativa dentro del entorno doméstico, establecer correlaciones temporales entre distintos dispositivos y obtener indicios relevantes para la investigación de los hechos.

### 1.2 Origen de la solicitud

Se solicita la intervención de un equipo de análisis forense digital por parte de las autoridades competentes, tras la notificación de un presunto homicidio ocurrido en el domicilio de la víctima.

La alerta inicial se produce mediante una llamada al servicio de emergencias 112 el 17 de julio de 2017 a las 15:31 horas (UTC+9), realizada por el conserje del edificio, quien informa de que una vecina habría sido atacada en su vivienda.

Posteriormente, a las 15:40 horas, los servicios policiales se personan en el lugar de los hechos, donde confirman el fallecimiento de una mujer en el salón de su domicilio, presentando indicios de muerte violenta por múltiples puñaladas. En la escena se encuentran el conserje y el esposo de la víctima, quien declara haber sido el primero en descubrir el cuerpo.

Dada la presencia de múltiples dispositivos digitales en la escena, como smartphones, pulseras inteligentes, sensores IoT, sistemas domóticos y dispositivos de red, así como la posible relevancia de estos en la reconstrucción de los hechos, se considera necesaria la intervención de especialistas en informática forense y análisis de entornos IoT.

### Objetivos de la intervención pericial

El equipo pericial deberá:

- Identificar y analizar todos los dispositivos digitales relevantes presentes en la escena del crimen.
- Garantizar la correcta preservación de las evidencias digitales y mantener la cadena de custodia.
- Extraer y analizar información útil para la reconstrucción de la línea temporal de los hechos.
- Determinar posibles anomalías, accesos o interacciones digitales relacionadas con el incidente.
- Contribuir a la identificación del autor o autores del hecho delictivo mediante el análisis de evidencias digitales.

## 1.3 Presentación de los firmantes

El presente informe forense digital ha sido elaborado por un equipo multidisciplinar de peritos informáticos especializados en análisis forense, respuesta ante incidentes y seguridad de sistemas. Todos los profesionales que firman este dictamen cuentan con experiencia en la adquisición, preservación y análisis de evidencias digitales en entornos complejos, incluyendo sistemas móviles, redes y dispositivos IoT.

El equipo responsable del análisis está compuesto por:

- **Nerea Candón Ramos:** Perita Informática especializada en la preservación de evidencias digitales y en el análisis de sistemas de archivos, garantizando la integridad y autenticidad de la información obtenida durante el proceso forense.

- **Asier González:** Perito Informático especializado en el análisis de memoria volátil y en la reconstrucción de artefactos de red, enfocado en la identificación de actividad relevante dentro de entornos de comunicaciones y sistemas interconectados.

- **Adrián Sánchez Torrejón:** Perito Informático con especialización en análisis forense de sistemas Linux y auditoría de código fuente, aportando experiencia en la evaluación de entornos basados en sistemas operativos abiertos.

- **Inca Vico Prieto:** Perita Informática especializada en inteligencia de amenazas y análisis de líneas temporales, encargada de correlacionar eventos digitales para la reconstrucción cronológica de los hechos investigados.

Este equipo actúa de forma coordinada en la ejecución del análisis forense, asegurando la correcta aplicación de metodologías técnicas, la trazabilidad de las evidencias y la objetividad en la interpretación de los resultados obtenidos.

### 1.4 Juramento

En cumplimiento de lo dispuesto en el artículo 335 de la Ley de Enjuiciamiento Civil, los peritos que suscriben declaran bajo juramento o promesa de decir verdad que han actuado y actuarán con la mayor objetividad posible, teniendo en cuenta tanto lo que pueda favorecer como lo que pueda perjudicar a las partes, siendo conscientes de las responsabilidades legales y penales en las que podrían incurrir en caso de incumplimiento de sus deberes como peritos.

Asimismo, declaran individualmente que no concurre en ninguno de ellos causa de abstención o recusación que pudiera comprometer su imparcialidad, independencia o la validez de su intervención en el presente informe, no manteniendo relación personal, profesional ni de cualquier otra índole con las partes implicadas en el procedimiento que pudiera afectar a la objetividad del dictamen.

Y para que así conste, firman la presente declaración en el lugar y fecha indicados.

#### 1.4.1 Fundamentos del análisis

El presente análisis se fundamenta en los principios de la informática forense digital, garantizando en todo momento la integridad, autenticidad y trazabilidad de las evidencias examinadas.

Se ha trabajado exclusivamente sobre copias forenses, exportaciones y ficheros de análisis facilitados para la práctica, evitando la manipulación de las evidencias originales, lo que asegura la validez del proceso de examen. Asimismo, se ha mantenido un enfoque objetivo e imparcial durante toda la investigación.

El estudio se ha basado en la correlación de múltiples fuentes de información, incluyendo artefactos procedentes de dispositivos móviles, elementos del ecosistema IoT doméstico, infraestructura de red, capturas de tráfico y otros recursos técnicos asociados al caso, con el objetivo de reconstruir los hechos y detectar eventos de interés forense.

Para ello, se han aplicado técnicas orientadas a la identificación de actividad de usuario, comunicaciones entre dispositivos, cambios de estado en recursos domóticos, exposición de servicios, registros temporales e indicadores relevantes para la reconstrucción cronológica del incidente, siguiendo metodologías reconocidas en el ámbito de la informática forense.

## 2. Objetivos

El presente informe de análisis forense digital tiene como finalidad la investigación técnica de un presunto homicidio ocurrido en un domicilio equipado con dispositivos móviles, sensores IoT y sistemas domésticos inteligentes, con el propósito de esclarecer los hechos a partir del examen de las evidencias digitales disponibles.

En este contexto, se establecen los siguientes objetivos específicos:

- **Establecer una línea temporal del incidente**, identificando de forma cronológica los eventos relevantes previos y posteriores a la muerte de la víctima, así como su posible relación con la actividad registrada por los distintos dispositivos analizados.

- **Determinar la actividad técnica de los dispositivos presentes en la vivienda**, mediante el análisis de artefactos digitales, capturas de red, registros de sistema y otros elementos disponibles, con el fin de identificar comportamientos relevantes para la investigación.

- **Correlacionar la información procedente de móviles, red e infraestructura domótica**, analizando la relación entre las distintas fuentes de evidencia para reconstruir el contexto tecnológico del domicilio y su posible vinculación con los hechos.

- **Evaluar la posible implicación de terceros o de accesos remotos sobre el entorno doméstico**, comprobando si existieron interacciones, cambios de estado o exposiciones de servicios que pudieran resultar relevantes en el desarrollo del caso.

- **Proponer conclusiones técnicas y medidas de mejora**, orientadas tanto al esclarecimiento del incidente como a la identificación de debilidades de seguridad o de preservación de evidencias observadas durante el análisis.

El cumplimiento de estos objetivos permitirá esclarecer la secuencia de los hechos, la relevancia de la actividad digital registrada y el posible valor probatorio de cada evidencia, proporcionando una base sólida para la elaboración de conclusiones técnicas debidamente fundamentadas.

## 3. Evidencia

En esta fase se analizaron diversas evidencias digitales relacionadas con el caso. Todas ellas fueron preservadas y, cuando resultó posible dentro del alcance de la práctica, verificadas mediante hash o mediante los mecanismos de control disponibles, con el fin de asegurar su integridad, permitir su examen técnico y facilitar la correlación de los hallazgos obtenidos.

### 3.1 Hallazgos por evidencia

Con el objetivo de mejorar la claridad y la fluidez del informe principal, las tablas completas de evidencias y hallazgos se han trasladado a los anexos. La información detallada relativa a la identificación de las evidencias, su descripción técnica y la relación de hallazgos puede consultarse en el **Anexo X** y el **Anexo Y**, respectivamente.

### 3.2 Recepción, preservación e integridad de las evidencias

Las evidencias digitales analizadas en el presente proyecto no fueron adquiridas directamente por los peritos firmantes, sino que fueron proporcionadas por el peticionario como conjunto de trabajo inicial. En consecuencia, el inicio de la cadena de custodia documentada en este informe se sitúa en el momento de la recepción formal de las adquisiciones forenses, exportaciones, capturas de tráfico y archivos derivados facilitados para su análisis.

A partir de dicha recepción, se adoptaron las siguientes medidas para preservar la integridad de las pruebas y garantizar una trazabilidad adecuada durante todo el proceso de examen:

- Se trabajó exclusivamente sobre las copias forenses, exportaciones y archivos facilitados, sin efectuar modificaciones sobre los ficheros originales proporcionados para la práctica.
  
- Se identificó individualmente cada evidencia mediante un código de referencia, nombre de archivo, tipo de evidencia y función dentro del caso, con el fin de asegurar su correcta trazabilidad a lo largo del análisis.
  
- Se verificó la correspondencia entre los archivos entregados y el listado de hashes de adquisición suministrado junto con las evidencias, utilizándolo como mecanismo de control de integridad cuando dicho material estaba disponible.

- Se mantuvo una separación lógica y documental entre las distintas fuentes analizadas, diferenciando claramente dispositivos móviles, artefactos IoT, capturas de red, informes parciales y demás evidencias relacionadas con el entorno doméstico investigado.

- Los artefactos y hallazgos obtenidos durante el examen fueron documentados de forma estructurada, indicando para cada uno de ellos su origen, recurso asociado y relación con los objetivos del proyecto.

- Las capturas, exportaciones visuales, tablas de hallazgos y documentos de trabajo generados durante el análisis se incorporaron como documentación de apoyo, actuando como soporte técnico del examen realizado, sin sustituir a la evidencia original.

- Durante la fase de análisis se procuró mantener la integridad lógica de las pruebas, evitando acciones de escritura, alteración o contaminación de los artefactos analizados.

- La trazabilidad del proceso quedó reflejada mediante la relación entre evidencia, hallazgo y recurso técnico asociado, así como a través del anexo técnico incluido en el informe.

En este contexto, la cadena de custodia documentada en el presente trabajo comprende las fases de recepción, identificación, verificación de integridad, organización, análisis y documentación de resultados sobre el material entregado por el peticionario. Por tanto, aunque la adquisición inicial no forma parte del alcance material de este informe, sí se ha garantizado la conservación, control documental e integridad de las evidencias desde el momento en que fueron puestas a disposición para su examen forense.

Esta metodología permite sostener que las pruebas han sido analizadas bajo criterios de preservación, integridad y trazabilidad documental, ajustándose al alcance académico de la práctica y a los requisitos exigidos para la correcta presentación del análisis forense.

| Fase          | Responsable | Acción realizada                                                    | Resultado                                                 |
| :------------ | :---------- | :------------------------------------------------------------------ | :-------------------------------------------------------- |
| Recepción     | Perito/a    | Recepción del conjunto de evidencias facilitado por el peticionario | Inicio de la cadena de custodia documentada en el informe |
| Verificación  | Perito/a    | Comprobación de hashes y controles de integridad disponibles        | Confirmación de integridad de los archivos analizados     |
| Organización  | Perito/a    | Clasificación de evidencias por tipo, origen y relación con el caso | Trazabilidad y orden documental garantizados              |
| Análisis      | Perito/a    | Examen forense de artefactos y correlación de hallazgos             | Obtención de evidencias técnicas relevantes               |
| Documentación | Perito/a    | Registro de hallazgos, capturas y anexo técnico                     | Conservación de la trazabilidad del proceso analítico     |

### Verificación de integridad de las evidencias proporcionadas

Con el fin de confirmar la validez de los hashes proporcionados junto con las evidencias entregadas por el peticionario, se procedió al cálculo local de los valores hash de las evidencias disponibles y a su comparación con la información de control suministrada.

| Archivo                                      | Hash proporcionado                                                             | Resultado |
| :------------------------------------------- | :----------------------------------------------------------------------------- | :-------- |
| `Alexa.zip`                                  | `SHA256:` `6c09813eea5475dc0011c547e7fb774cfbd7216cafdeeb9a8308306046c14edf`   | Coincide  |
| `InformeDiagnosticoOnHub`                    | `SHA256:` `4767513d714698afcd7506dd2304528a8db8243e2dff1be6e1ede591d0d19f83`   | Coincide  |
| `E001SmartTVMMC.000`                         | `SHA256:` `b63ce0ff7ed7f601a097b0e5a9a761a6c8d0ad16b69b6bc370f955a711922adc`   | Coincide  |
| `E001SmartTVMMC.001`                         | `SHA256:` `1edf4fc070173bd5dde93f80488aaa86722227a26b4535a51e012299701415e174` | Coincide  |
| `E001SmartTVMMC.002`                         | `SHA256:` `8673c5d4a9a6c7fd833157c852a420eb20e79504e1056568b8a784c1df39173f`   | Coincide  |
| `E001SmartTVMMC.003`                         | `SHA256:` `1ee787af7a980499e1d00748886baed0f65d76c207918c90f889129e1b33eeef`   | Coincide  |
| `E001SmartTVMMC.004`                         | `SHA256:` `8ffe67b7a59e613ef8e82987639f709b565424f7a0d08f02db53175b4644998bd`  | Coincide  |
| `E001SmartTVMMC.005`                         | `SHA256:` `d68319276045d9151a4fc1705596a2e9675991173e13d83e8e250152d672201b`   | Coincide  |
| `E001SmartTVMMC.006`                         | `SHA256:` `c7f4951e1b9cca5156c1a18f9034810a472450c988df48f2262dd80f631a8b30`   | Coincide  |
| `E001SmartTVMMC.007`                         | `SHA256:` `59c29fe200bf370ad90cc5dd54a7b56920fc4261012324efcd9224dcd70b50dd`   | Coincide  |
| `E001SmartTVMMC.info`                        | `SHA256:` `da7a3a640bd54d72e9ff72465add27fe636381205f2c6f9b7da78dc3176f457f`   | Coincide  |
| `Trafico_SmartHome_PorIP.pcap`               | `SHA256:` `a4664f1719d26382edd6d352cc8715fea3ee73bbb00245d71943fbacbbeeca3e`   | Coincide  |
| `Tráfico_SmartHome_PorCOAP.pcap`             | `SHA256:` `f5ad42a50ca0d16261c1ca4742d78fd99c9e7fc6ab67fdb3a53909ff7f786ce0`   | Coincide  |
| `SHV-E250S_Physical_20170718_CACHE.mdf`      | `SHA256:` `260a0c26ba37da4c432864b55011682673848e29a40a0ed58b6fe05c42f8d649`   | Coincide  |
| `SHV-E250S_Physical_20170718_EFS.mdf`        | `SHA256:` `b5edeacf9433e743c9bf5233868f61a921e2d7ad9a02ff745affdac3c4834955`   | Coincide  |
| `SHV-E250S_Physical_20170718_HIDDEN.mdf`     | `SHA256:` `12d1ba5aceb78efa65a8b7af1259441ff0be0de3478b8314300920cbc37e25cc`   | Coincide  |
| `SHV-E250S_Physical_20170718_RADIO.mdf`      | `SHA256:` `2b61618e80c707db8b7f35881e289175fb618570b547209fa9812ce3a3325317`   | Coincide  |
| `SHV-E250S_Physical_20170718_SYSTEM.mdf`     | `SHA256:` `9c53cfa7063eeb08f7666626d5d883dd8283509eeee6d3b0057eecfa20669b17`   | Coincide  |
| `SHV-E250S_Physical_20170718_TOMBSTONES.mdf` | `SHA256:` `14194c53217e71e118f2245e7364c3ec7b04e9c6bc7a9f1071e1e920b009459b`   | Coincide  |
| `SHV-E250S_Physical_20170718_USERDATA.mdf`   | `SHA256:` `ae38cbb62233cadd820b0660e8ae70ea7f0fce67630a498fed88daac9160a6f`    | Coincide  |
| `SHV-E250L_Physical_20170717_EFS.mdf`        | `SHA256:` `eefae2ca8da161dd115ebf29a81611cb7a1879563befdd67919cb6b859845aa3`   | Coincide  |
| `SHV-E250L_Physical_20170717_HIDDEN.mdf`     | `SHA256:` `01e9df3c7bd977e67320e9ab6643c696a63258bd62c63a5548304d640f79c277`   | Coincide  |
| `SHV-E250L_Physical_20170717_RADIO.mdf`      | `SHA256:` `0694e0af93ffef502891473833e5d089136062e86c6744a8b6be087c0deff944`   | Coincide  |
| `SHV-E250L_Physical_20170717_SYSTEM.mdf`     | `SHA256:` `5c36128d09fdc56500ff4831609904d32a6a62c032e976ecfda77d4b3853a68e`   | Coincide  |
| `SHV-E250L_Physical_20170717_TOMBSTONES.mdf` | `SHA256:` `4cc491cc501395871947b98f888c9413d77f3a16eca43a911716ad3a36eeb07`    | Coincide  |
| `SHV-E250L_Physical_20170717_USERDATA.mdf`   | `SHA256:` `1640a9e0ab2d3f235c4d1280fdc1c12b5998648fc942b12012de393d0a74ea65`   | Coincide  |

Imagen 1. Verificación hash MD5 de la evidencia de Alexa
![alt text](img/hash-MD5_ALEXAZIP.png)

Imagen 2. Verificación hash de la evidencia del movil del marido de la victima
![alt text](img/hash-movil-marido.png)

Imagen 3. Verificación hash de la evidencia del movil de la victima
![alt text](img/hash-movil-victima.png)

Imagen 4. Verificación hash de la evidencia Google onhub
![alt text](img/hash-onhub.png)

Imagen 5. Verificación hash SHA256 de la evidencia de Alexa
![alt text](img/hash-SHA256_ALEXAZIP.png)

Imagen 6. Verificación hash de la evidencia de tráfico de red de la smarthome PorCOAP
![alt text](img/hash-sha256-smarthome-PorCOAP.png)

Imagen 7. Verificación hash de la evidencia de tráfico de red de la smarthome PorIP
![alt text](img/hash-sha256-smarthome-PorIP.png)

Imagen 8. Verificación hash de la evidencia de la smart TV
![alt text](img/hash-tv.png)

## 4. Análisis
###  4.1 Herramientas utilizadas

Para garantizar la validez legal y técnica de este informe, se han empleado herrameintas de software forense de reconocimiento internacional, siguiendo protocolos que aseguran la no alteración de la prueba original:

- **Autopsy (v4.21.0):** utilizado como plataforma principal de análisis forense para examinar aretefactos digitales extraídos de los dispositivos intervenidos. Su uso permitió estructurar la evidencia, localizar artefactos de interés y relacionar hallazgos procedentes de distintas fuentes con valor para la investigación.
  
- **Whireshark:** Empleado para el análisis de tráfico de red capturado en los archivos PCAP asociados al entorno domótico. Mediante esta herramienta se identificaron conversaciones entre dispositivos, protocolos utilizados, eventos CoAP y HTTP, así como comunicaciones relevantes para la reconstrucción temporal de los hechos.
  
- **FTK Imager:** utilizado para la visualización y tratamiento inicial de las evidencias digitales, así como para la comprobación de la estructura de los ficheros adquiridos y la verificación básica de integridad mediante hashes. Esta herramienta resulta especialmente adecuada en entornos forenses porque permite trabajar sobre imágenes sin modificar la evidencia original.

- **Audacity:** empleado para el tratamiento de los audios obtenidos del dispositivo Amazon Alexa, con el objetivo de mejorar su inteligibilidad y reducir el ruido de fondo presente en las grabaciones. Para ello, esta herramienta permite aplicar funciones de reducción de ruido, filtrado y otros ajustes de limpieza sonora que faiclitan una revisión más clara del contenido de voz. 

### 4.2 Análisis de hallazgos

#### 4.2.1 Análisis del tráfico de red del SmartHome

El análisis de los ficheros `Trafico_SmartHome_PorIP.pcap` y `Tráfico_SmartHome_PorCOAP.pcap` permitió identificar un ecosistema domótico activo durante la ventana temporal comprendida entre las **09:00:58** y las **09:57:59** UTC del **17 de julio de 2017**. El tráfico dominante se concentra entre las direcciones IP **203.253.250.34** y **203.253.250.32**, que constituyen los nodos principales de la infraestructura IoT examinada.

**Telemetría continua:** En la captura específica de CoAP se registraron 4830 paquetes, de los cuales 4828 pertenecen a la conversación principal entre ambos nodos. Además, en el tráfico IP aparecen peticiones HTTP asociadas a la ruta `/v1.0/clients/DollHouse_Secu5/...`, lo que permite vincular uno de los dispositivos con un cliente IoT identificado como `DollHouse_Secu5`.

**Flujos periódicos diferenciados:** Se detectaron cuatro flujos CoAP recurrentes, asociados a los puertos origen **1024**, **1150**, **1223** y **15684**, con cargas en texto claro y patrones estables. Este comportamiento es compatible con telemetría procedente de distintas fuentes lógicas del entorno doméstico, aunque no permite asignar con certeza cada flujo a un sensor físico concreto únicamente con estas capturas. El hecho de que estas cargas se transmitan en texto claro permite observar directamente patrones de monitorización y control dentro del ecosistema IoT, sin que en esta captura exista cifrado de aplicación que oculte los estados intercambiados.

**Cambios remotos de estado:** Se identificaron dos eventos no periódicos especialmente relevantes. El primero se produjo a las 09:13:17 UTC, mediante una secuencia HTTP PUT y posterior CoAP PUT sobre la ruta `/3201/0/5550`, confirmada con respuesta `2.04 Changed`, correspondiente a un cambio remoto del estado de un recurso Digital Output. El segundo tuvo lugar a las 09:20:26 UTC, sobre la ruta `/3312/1/5850`, correspondiente a una acción de control `On/Off` sobre un recurso Power Control. En ambos casos, la secuencia observada refleja una orden remota efectiva traducida desde `HTTP` a `CoAP` y confirmada por el propio dispositivo. Estos dos eventos constituyen el hallazgo más relevante del análisis de red, ya que no representan simple telemetría pasiva, sino acciones remotas efectivas sobre recursos domóticos, confirmadas por el propio dispositivo mediante respuesta `2.04 Changed`. La secuencia HTTP seguida de traducción inmediata a CoAP es, además, compatible con una arquitectura en la que **203.253.250.32** actúa como pasarela o concentrador y **203.253.250.34** como cliente IoT gestionado. No obstante, con las capturas analizadas no es posible determinar qué actuador físico concreto ejecutó cada orden.

**Exposición del servicio:** El nodo **203.253.250.32** aparece accesible o visible desde Internet, recibiendo sondeos hacia puertos como 23/tcp, 22/tcp, 80/tcp, 53/udp, 123/udp, 3306/tcp y 3389/tcp. Además, a las 09:51:08 UTC, la dirección **2.105.13.142** realizó una petición `CoAP GET /.well-known/core` al puerto 5683, obteniendo una respuesta `2.05 Content`, lo que acredita que el servicio CoAP estaba públicamente descubrible y permitía la enumeración remota de recursos expuestos.

**Actividad saliente del host:** Entre las 09:38:07 y las 09:38:09 UTC, el nodo **203.253.250.32** resolvió `rkhunter.sourceforge.net` mediante el DNS 210.115.225.11 y descargó varios ficheros utilizando `Wget/1.14 (linux-gnu)`. Este comportamiento quedó registrado como actividad de mantenimiento o verificación del sistema dentro del periodo analizado.

![5850](./img/204changed-5850.png)
Imagen 9. Confirmación efectiva de una segunda orden remota

![2014](./img/204changed.png)
Imagen 10. Confirmación efectiva de una orden remota.

![wellknowcore](./img/wellknowcore.png)
Imagen 11. Exposición pública del servicio CoAP.


#### 4.2.2 Análisis del informe de diagnóstico del router Google OnHub

El análisis del archivo de diagnóstico del router permitió examinar la configuración de red, la segmentación de interfaces y varios elementos de actividad local relevantes para la investigación. La evidencia muestra que la vivienda disponía de una red principal y una red de invitados diferenciadas, así como parámetros de configuración no habituales para un entorno doméstico estándar.

**Actividad en red de invitados:** En la interfaz `br-guest` se identificó un dispositivo con dirección IP **192.168.1.167**. La presencia de actividad en esta red segmentada resulta relevante desde el punto de vista forense, dado que introduce un elemento adicional dentro del entorno de comunicaciones de la vivienda.

**Configuración DNS específica:** El router tenía configurado manualmente el servidor DNS **210.115.225.11**, además de los DNS de Google. Este dato resulta consistente con el tráfico saliente observado en los PCAP, donde el nodo 203.253.250.32 utiliza ese mismo DNS para resolver `rkhunter.sourceforge.net`, estableciendo una correlación técnica entre la configuración del router y la actividad registrada en red.

**Actividad en red principal:** En la interfaz `br-lan` aparece registrado el dispositivo con IP **192.168.86.25**. Asimismo, el análisis del archivo del router sitúa actividad asociada a la Smart TV basada en **Raspberry Pi** en el intervalo aproximado entre las 15:01 y las 15:17, seguida de una interrupción brusca, delimitando una franja temporal concreta de interés para la correlación con el resto de evidencias.

**Estado del sistema:** El router ejecutaba la versión **9460.40.5**, y el contenido del archivo de diagnóstico incluye fragmentos de memoria y parámetros de bajo nivel del sistema. Esta circunstancia permitió constatar que la evidencia analizada no se limita a un resumen superficial de configuración, sino que contiene información técnica extensa sobre el estado del dispositivo.

#### 4.2.3 Análisis forense del smartphone del marido

El examen del terminal intervenido al marido de la víctima se realizó mediante **Autopsy** a partir de la adquisición facilitada para la investigación. El dispositivo fue identificado como un **Samsung Galaxy Note II LTE (SHV-E250L)**, con sistema operativo **Android 4.4.2** y firmware **E250LKLUKOH4**.

**Aplicaciones instaladas:** Entre las aplicaciones de usuario localizadas en el terminal destacan una aplicación de control remoto para **Kodi/XBMC**, la plataforma de música coreana **MelOn**, así como aplicaciones de uso habitual como **YouTube** y **Chrome**. La presencia de estas aplicaciones sitúa el terminal dentro de un entorno doméstico tecnológicamente integrado y compatible con el uso de un sistema multimedia conectado.

**Historial de uso:** El análisis de actividad del dispositivo reflejó dos marcas temporales relevantes. La aplicación **MelOn** (com.iloen.melon) figura con último uso el 16 de julio de 2017 a las 18:52:54 (GMT+9), mientras que **Kore** (org.xbmc.kore) registra último uso el 17 de julio de 2017 a las 15:04:52 (GMT+9). Este último dato documenta una interacción con el sistema multimedia del domicilio dentro de la franja horaria objeto de análisis.

![historial](./img/historial.png)
Imagen 12. Historial de uso de la aplicación Kore en el smartphone del marido.

**Historial web:** El historial de navegación examinado no mostró accesos directamente incriminatorios, pero sí búsquedas y visitas relacionadas con domótica, programación, páginas de Samsung y recursos técnicos. Estas entradas reflejan un patrón de uso compatible con familiaridad técnica respecto del ecosistema conectado presente en la vivienda.

![historial](./img/historial2.png)
Imagen 13. Historial de navegación web en el smartphone del marido.

![historial](./img/historial3.png)
Imagen 14. Historial de navegación web en el smartphone del marido.


#### 4.2.4 Análisis de dispositivos Bluetooth vinculados al smartphone del marido

A partir del archivo `bt_config.xml`del sistema se identificaron varios dispositicos Bluetooth emparejados o detectados por el terminal analizado. Entre ellos figuran una pulsera de actividad, un altavoz inteligente tipo *Alexa*, unos auriculares inalámbricos, un dispositivo móvil adicional y otros elementos del ecosistema digital de la vivienda.

**Dispositivo Alexa:** Se localizó el dispositivo `Echo-2W5`, con dirección MAC `74:c2:46:88:5d:09` y marca temporal de conexión del **16 de julio de 2017** a las 08:35:50 UTC. Este registro acredita la asociación del terminal con un altavoz inteligente presente en el entorno analizado.

**Auriculares Bluetooth:** También se identificaron los auriculares `LG HBS900`, con dirección MAC `b8:ad:3e:01:5b:6a` y timestamp del 16 de julio de 2017 a las 08:24:16 UTC. El archivo conserva, además, metadatos técnicos adicionales asociados a este emparejamiento.

**Otros dispositivos vinculados:** El artefacto recoge igualmente el dispositivo `MI1A`, con dirección MAC `88:0f:10:f6:c8:b7` y marca temporal del 16 de julio de 2017 a las 08:35:53 UTC, así como el dispositivo `Betty (SHV-E250L)`, con dirección MAC `1c:af:05:9e:19:74` y timestamp del 13 de julio de 2017 a las 07:38:53 UTC. En conjunto, estos registros documentan la proximidad tecnológica del terminal analizado respecto de varios dispositivos relevantes del ecosistema investigado.

![Dispositivos Bluetooth](./img/gmail-bluetooth.png)
Imagen 15. Dispositivos Bluetooth vinculados al smartphone del marido.

#### 4.2.5 Análisis de los audios de Amazon Echo Alexa

El análisis de los audios y del historial de actividad del dispositivo **Amazon Echo Alexa** permitió identificar varios elementos de interés dentro de la franja temporal vinculada al homicidio. Para facilitar su examen, los archivos de audio fueron sometidos a un proceso de acondicionamiento técnico mediante **Audacity**, orientado a mejorar la inteligibilidad de las voces y sonidos de fondo sin alterar el contenido de las grabaciones.

**Voz masculina no coincidente:** En el audio 1 se escucha la voz de un hombre cuyo tono no coincide con el del varón que aparece en el resto de audios revisados. Este hallazgo resulta relevante porque introduce la posible presencia de una segunda voz masculina en el entorno doméstico, extremo que debe ser puesto en relación con la declaración del marido, quien manifestó que acababan de mudarse y que no conocían a nadie en la ciudad.

**Discusión registrada por Alexa:** En el archivo de historial identificado como `history first page.png` se observa actividad del dispositivo alrededor de las 3:12 PM del día 17 de julio homicidio. En esa misma franja temporal se sitúan los audios 7 y 8, en los que se captan fragmentos de una conversación con lo que se puede interpretar como tono de discusión. En el audio 7 se escucha a un varón decir: “how could you do this what are the...”, mientras que en el audio 8 se registra la expresión: “what do this to me we said we would what are you thinking”.

![discusión](./img/history%20first%20page.png)
Imagen 16. Discusión registrada por Alexa.

**Correlación temporal con los hechos:** La presencia de estos fragmentos de voz en torno a las 15:12 resulta de especial interés analítico, ya que documenta una interacción verbal en el interior de la vivienda dentro de la franja crítica de los hechos. El contenido tonal y contextual de las expresiones registradas es compatible con una discusión o confrontación entre al menos dos personas en el domicilio.

**Contraste con la versión aportada:** Estos registros de Alexa deben correlacionarse con la declaración del marido, quien afirmó que ambos llegaron a casa alrededor de las 15:00, que él se colocó los auriculares y se estaba viendo una película en el dormitorio, y que posteriormente encontró a la víctima sin vida. La captación de expresiones compatibles con una discusión verbal en torno a las 15:12 introduce una discrepancia temporal y contextual entre la actividad registrada por el dispositivo y la versión inicialmente aportada.

#### 4.2.6 Información del smartphone de la víctima 

Se identificaron los principales parámetros técnicos del dispositivo. Se trata de un **Samsung Galaxy Note II LTE** (modelo SHV-E250L) con un sistema operativo `Android 4.4.2`, correspondiente al identificador interno `tOltegt`. 

La compilación del sistema fue generada el **24 de agosto de 2015** a las **16:27:41(KST)**.

Se detecta una configuración regional inconsistente en el dispositivo. Aunque el idioma principal está configurado en inglés y la región en Reino Unido (GB), la zona horaria activa corresponde a Seúl (KST).


### 4.3 Línea temporal

| Nº ev. | Fecha y hora (UTC/CEST) | Artefacto / Fuente                 | Evento                                                              | Implicación forense                                                                       |
| ------ | ----------------------- | ---------------------------------- | ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 01     | 13/07 07:38:53          | Bluetooth Config (`bt_config.xml`) | Vinculación del dispositivo "Betty (SHV-E250L)".                    | Antecedentes: Registro de conexiones previas en el ecosistema digital.                    |
| 02     | 16/07 08:24:16          | Bluetooth Config (`bt_config.xml`) | Conexión de auriculares LG HBS900.                                  | Actividad previa: Uso de accesorios multimedia por parte del usuario.                     |
| 03     | 16/07 08:35:50          | Bluetooth Config (`bt_config.xml`) | Vinculación del dispositivo "Echo-2W5" (Alexa).                     | Configuración: Asociación del terminal del marido con el altavoz inteligente.             |
| 04     | 16/07 18:52:54          | App Usage (Samsung SHV-E250L)      | Último uso registrado de la aplicación MelOn.                       | Hábitos: Actividad multimedia el día anterior a los hechos.                               |
| 05     | 17/07 09:13:17          | Tráfico de red (HTTP/CoAP)         | Cambio de estado remoto en recurso Digital Output (`2.04 Changed`). | Interacción IoT: Ejecución de orden remota sobre dispositivo domótico.                    |
| 06     | 17/07 09:20:26          | Tráfico de red (HTTP/CoAP)         | Acción de control On/Off sobre Power Control (`/3312/1/5850`).      | Interacción IoT: Actividad de control efectiva sobre actuadores de la vivienda.           |
| 07     | 17/07 09:51:08          | Tráfico de red (CoAP)              | Petición de descubrimiento de servicios desde IP externa.           | Vulnerabilidad: Exposición pública y enumeración de recursos del Smart Home.              |
| 08     | 17/07 15:01-15:17       | Router (Google OnHub)              | Actividad registrada de la Smart TV (Raspberry Pi).                 | Contexto: Uso del sistema multimedia en la ventana temporal del suceso.                   |
| 09     | 17/07 15:04:52          | App Usage (Samsung SHV-E250L)      | Último uso de la aplicación Kore (Kodi/XBMC).                       | Actividad: Interacción con el control remoto multimedia del domicilio.                    |
| 10     | 17/07 15:12 (aprox.)    | Audios Amazon Echo (Alexa)         | Registro de discusión y voz masculina no coincidente con el marido. | Indicio crítico: Discrepancia con la versión del testigo y posible presencia de terceros. |
| 11     | 17/07 15:31             | Llamada Emergencias (112)          | Notificación del conserje sobre el ataque a una vecina.             | Notificación: Inicio de la respuesta oficial ante el incidente.                           |
| 12     | 17/07 15:40             | Acta Policial                      | Personación policial y confirmación del fallecimiento.              | Escena: Hallazgo del cuerpo y presencia de testigos en el lugar.                          |


## 5. Conclusiones
### 5.1 Conclusiones

Tras el examen metódico de las evidencias digitales proporcionadas y el análisis de los artefactos IoT, de red y móviles, se exponen las siguientes conclusiones técnico-forenses:

* **Primera**: Se ha confirmado la existencia de una discusión verbal registrada por el dispositivo Amazon Echo Alexa aproximadamente a las 15:12 horas del día de los hechos. El contenido de las grabaciones capta expresiones de confrontación y una voz masculina que, tras el análisis técnico, no guarda una coincidencia clara con el registro de voz del marido de la víctima.
* **Segunda**: El análisis del tráfico de red revela que el sistema domótico de la vivienda era vulnerable y se encontraba expuesto a Internet, permitiendo el descubrimiento de servicios y la enumeración de recursos desde direcciones IP externas.
* **Tercera**: Se han documentado acciones de control remoto efectivas sobre recursos de la vivienda (cambios de estado en salidas digitales y control de energía) mediante protocolos CoAP y HTTP durante la mañana del incidente, lo que acredita una interacción activa con el ecosistema inteligente del hogar.
* **Cuarta**: Existe una correlación técnica entre el uso de la aplicación de control multimedia en el smartphone del marido (15:04:52) y la actividad de la Smart TV registrada en el router (15:01-15:17), lo que sitúa la actividad del terminal dentro de la ventana temporal crítica de los hechos.
* **Quinta**: Los hallazgos digitales introducen contradicciones significativas respecto a la declaración inicial del marido sobre la ausencia de terceros en la vivienda y la cronología de los eventos, basándose especialmente en los audios recuperados y la actividad de red analizada.

### 5.2 Firma de los peritos

El presente informe forense ha sido elaborado exclusivamente para las finalidades expuestas en el apartado 2 del presente documento, consistentes en la investigación técnica de un presunto caso de homicidio, la obtención de evidencias de la actividad en la vivienda a través de sistemas domóticos e IoT, la determinación de la posible presencia de terceros mediante el análisis de registros de voz del asistente Amazon Echo Alexa, y el análisis del tráfico de red y dispositivos móviles vinculados para reconstruir la secuencia de los hechos.

En consecuencia, su comunicación, cesión o puesta a disposición deberá limitarse a los órganos jurisdiccionales competentes, a las partes personadas en el procedimiento y a sus respectivos representantes o asesores jurídicos, no pudiendo destinarse a fines distintos de los expresamente indicados en este informe.

Del mismo modo, no se asume responsabilidad profesional alguna frente a terceros ajenos a los destinatarios anteriormente señalados que, en su caso, accedan al contenido del presente documento sin la previa autorización expresa y escrita de la parte emisora.

El presente dictamen pericial se emite sobre la base de las evidencias analizadas, incluyendo capturas de tráfico de red (protocolos HTTP y CoAP), registros del router Google OnHub, archivos de audio del dispositivo Alexa, configuraciones Bluetooth y el historial de uso de aplicaciones del terminal móvil Samsung SHV-E250L, todo ello tratado conforme a los principios de integridad, autenticidad, trazabilidad y objetividad pericial descritos en este informe.

Y para que así conste, se firma el presente informe en Cádiz, a 13 de mayo de 2026.

Nerea Candón Ramos  
Asier González  
Adrián Sánchez Torrejón  
Inca Vico Prieto  

# Anexos
## ANEXO X: Evidencias

### Evidencia 1: Archivo Alexa.zip del dispositivo Amazon Echo con Alexa

| Campo                      | Valor                                                                                                                                                                             |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-001                                                                                                                                                                           |
| Tipo de evidencia          | Archivo comprimido / exportación de evidencia                                                                                                                                     |
| Nombre del archivo         | Alexa.zip                                                                                                                                                                         |
| Formato asociado           | ZIP                                                                                                                                                                               |
| Hash SHA256                | 6c09813eea5475dc0011c547e7fb774cfbd7216cafdeeb9a8308306046c14edf                                                                                                                  |
| Función en el caso         | Evidencia potencial para el análisis de actividad del asistente doméstico, interacciones por voz, configuración y eventos relacionados con el entorno inteligente de la vivienda. |
| Observaciones              | La evidencia se presenta como archivo comprimido y su integridad puede verificarse mediante el hash SHA256 aportado.                                                              |

### Evidencia 2: Archivo InformeDiagnosticoOnHub del router wifi Google OnHub

| Campo                      | Valor                                                                                                                                                                           |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-002                                                                                                                                                                         |
| Tipo de evidencia          | Informe o volcado de diagnóstico                                                                                                                                                |
| Nombre del archivo         | InformeDiagnosticoOnHub                                                                                                                                                         |
| Formato asociado           |                                                                                                                                                                                 |
| Hash SHA256                | 4767513d714698afcd7506dd2304528a8db8243e2dff1be6e1ede591d0d19f83                                                                                                                |
| Función en el caso         | Evidencia relevante para revisar configuración de red, estado del router, conectividad y posibles datos útiles para correlacionar la actividad de la infraestructura doméstica. |
| Observaciones              | La evidencia se presenta como informe o volcado de diagnóstico y su integridad puede verificarse mediante el hash SHA256 aportado.                                              |

### Evidencia 3: Archivo E001SmartTVMMC.000 de la Raspberry Pi conectada a la TV

| Campo                      | Valor                                                                                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-003                                                                                                                                |
| Tipo de evidencia          | Segmento de imagen de almacenamiento                                                                                                   |
| Nombre del archivo         | E001SmartTVMMC.000                                                                                                                     |
| Formato asociado           |                                                                                                                                        |
| Hash SHA256                | b63ce0ff7ed7f601a097b0e5a9a761a6c8d0ad16b69b6bc370f955a711922adc                                                                       |
| Función en el caso         | Evidencia relevante para reconstruir el uso de la SmartTV y la actividad registrada en el sistema multimedia de la vivienda.           |
| Observaciones              | La evidencia se presenta como segmento de imagen de almacenamiento y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 4: Archivo E001SmartTVMMC.001 de la Raspberry Pi conectada a la TV

| Campo                      | Valor                                                                                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-004                                                                                                                                |
| Tipo de evidencia          | Segmento de imagen de almacenamiento                                                                                                   |
| Nombre del archivo         | E001SmartTVMMC.001                                                                                                                     |
| Formato asociado           |                                                                                                                                        |
| Hash SHA256                | 1edf4fc070173bd5dde93f80488aaa86722227a26b4535a51e012299701415e174                                                                     |
| Función en el caso         | Evidencia relevante para reconstruir el uso de la SmartTV y la actividad registrada en el sistema multimedia de la vivienda.           |
| Observaciones              | La evidencia se presenta como segmento de imagen de almacenamiento y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 5: Archivo E001SmartTVMMC.002 de la Raspberry Pi conectada a la TV

| Campo                      | Valor                                                                                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-005                                                                                                                                |
| Tipo de evidencia          | Segmento de imagen de almacenamiento                                                                                                   |
| Nombre del archivo         | E001SmartTVMMC.002                                                                                                                     |
| Formato asociado           |                                                                                                                                        |
| Hash SHA256                | 8673c5d4a9a6c7fd833157c852a420eb20e79504e1056568b8a784c1df39173f                                                                       |
| Función en el caso         | Evidencia relevante para reconstruir el uso de la SmartTV y la actividad registrada en el sistema multimedia de la vivienda.           |
| Observaciones              | La evidencia se presenta como segmento de imagen de almacenamiento y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 6: Archivo E001SmartTVMMC.003 de la Raspberry Pi conectada a la TV

| Campo                      | Valor                                                                                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-006                                                                                                                                |
| Tipo de evidencia          | Segmento de imagen de almacenamiento                                                                                                   |
| Nombre del archivo         | E001SmartTVMMC.003                                                                                                                     |
| Formato asociado           |                                                                                                                                        |
| Hash SHA256                | 1ee787af7a980499e1d00748886baed0f65d76c207918c90f889129e1b33eeef                                                                       |
| Función en el caso         | Evidencia relevante para reconstruir el uso de la SmartTV y la actividad registrada en el sistema multimedia de la vivienda.           |
| Observaciones              | La evidencia se presenta como segmento de imagen de almacenamiento y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 7: Archivo E001SmartTVMMC.004 de la Raspberry Pi conectada a la TV

| Campo                      | Valor                                                                                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-007                                                                                                                                |
| Tipo de evidencia          | Segmento de imagen de almacenamiento                                                                                                   |
| Nombre del archivo         | E001SmartTVMMC.004                                                                                                                     |
| Formato asociado           |                                                                                                                                        |
| Hash SHA256                | 8ffe67b7a59e613ef8e82987639f709b565424f7a0d08f02db53175b4644998bd                                                                      |
| Función en el caso         | Evidencia relevante para reconstruir el uso de la SmartTV y la actividad registrada en el sistema multimedia de la vivienda.           |
| Observaciones              | La evidencia se presenta como segmento de imagen de almacenamiento y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 8: Archivo E001SmartTVMMC.005 de la Raspberry Pi conectada a la TV

| Campo                      | Valor                                                                                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-008                                                                                                                                |
| Tipo de evidencia          | Segmento de imagen de almacenamiento                                                                                                   |
| Nombre del archivo         | E001SmartTVMMC.005                                                                                                                     |
| Formato asociado           |                                                                                                                                        |
| Hash SHA256                | d68319276045d9151a4fc1705596a2e9675991173e13d83e8e250152d672201b                                                                       |
| Función en el caso         | Evidencia relevante para reconstruir el uso de la SmartTV y la actividad registrada en el sistema multimedia de la vivienda.           |
| Observaciones              | La evidencia se presenta como segmento de imagen de almacenamiento y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 9: Archivo E001SmartTVMMC.006 de la Raspberry Pi conectada a la TV

| Campo                      | Valor                                                                                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-009                                                                                                                                |
| Tipo de evidencia          | Segmento de imagen de almacenamiento                                                                                                   |
| Nombre del archivo         | E001SmartTVMMC.006                                                                                                                     |
| Formato asociado           |                                                                                                                                        |
| Hash SHA256                | c7f4951e1b9cca5156c1a18f9034810a472450c988df48f2262dd80f631a8b30                                                                       |
| Función en el caso         | Evidencia relevante para reconstruir el uso de la SmartTV y la actividad registrada en el sistema multimedia de la vivienda.           |
| Observaciones              | La evidencia se presenta como segmento de imagen de almacenamiento y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 10: Archivo E001SmartTVMMC.007 de la Raspberry Pi conectada a la TV

| Campo                      | Valor                                                                                                                                  |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-010                                                                                                                                |
| Tipo de evidencia          | Segmento de imagen de almacenamiento                                                                                                   |
| Nombre del archivo         | E001SmartTVMMC.007                                                                                                                     |
| Formato asociado           |                                                                                                                                        |
| Hash SHA256                | 59c29fe200bf370ad90cc5dd54a7b56920fc4261012324efcd9224dcd70b50dd                                                                       |
| Función en el caso         | Evidencia relevante para reconstruir el uso de la SmartTV y la actividad registrada en el sistema multimedia de la vivienda.           |
| Observaciones              | La evidencia se presenta como segmento de imagen de almacenamiento y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 11: Archivo E001SmartTVMMC.info de la Raspberry Pi conectada a la TV

| Campo                      | Valor                                                                                                                                                 |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-011                                                                                                                                               |
| Tipo de evidencia          | Archivo de información asociado a imagen segmentada                                                                                                   |
| Nombre del archivo         | E001SmartTVMMC.info                                                                                                                                   |
| Formato asociado           | INFO                                                                                                                                                  |
| Hash SHA256                | da7a3a640bd54d72e9ff72465add27fe636381205f2c6f9b7da78dc3176f457f                                                                                      |
| Función en el caso         | Evidencia de apoyo para la identificación y tratamiento técnico de la imagen de la SmartTV.                                                           |
| Observaciones              | La evidencia se presenta como archivo de información asociado a imagen segmentada y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 12: Archivo kodi.log de la Raspberry Pi conectada a la TV

| Campo                      | Valor                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Identificador de evidencia | EVD-012                                                                                                                  |
| Tipo de evidencia          | Archivo de log                                                                                                           |
| Nombre del archivo         | kodi.log                                                                                                                 |
| Formato asociado           | LOG                                                                                                                      |
| Hashes                     | MD5: f8165ddf8b3f28bb7352a2b360b9a66a<br>SHA1: 73c3fe2d9e2f63d3bace2ab3ae796388990e5a80                                  |
| Función en el caso         | Evidencia clave para reconstruir la actividad de reproducción y uso del sistema multimedia de la vivienda.               |
| Observaciones              | La evidencia se presenta como archivo de log y su integridad puede verificarse mediante los hashes MD5 y SHA1 aportados. |

### Evidencia 13: Archivo Trafico_SmartHome_PorIP.pcap del tráfico de red de la vivienda

| Campo                      | Valor                                                                                                                               |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-013                                                                                                                             |
| Tipo de evidencia          | Captura de tráfico de red                                                                                                           |
| Nombre del archivo         | Trafico_SmartHome_PorIP.pcap                                                                                                        |
| Formato asociado           | PCAP                                                                                                                                |
| Hash SHA256                | a4664f1719d26382edd6d352cc8715fea3ee73bbb00245d71943fbacbbeeca3e                                                                    |
| Función en el caso         | Evidencia esencial para analizar comunicaciones IP, exposición de servicios, actividad de red y su posible relación con los hechos. |
| Observaciones              | La evidencia se presenta como captura de tráfico de red y su integridad puede verificarse mediante el hash SHA256 aportado.         |

### Evidencia 14: Archivo Tráfico_SmartHome_PorCOAP.pcap del tráfico de red de la vivienda

| Campo                      | Valor                                                                                                                                                 |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identificador de evidencia | EVD-014                                                                                                                                               |
| Tipo de evidencia          | Captura de tráfico de red                                                                                                                             |
| Nombre del archivo         | Tráfico_SmartHome_PorCOAP.pcap                                                                                                                        |
| Formato asociado           | PCAP                                                                                                                                                  |
| Hash SHA256                | f5ad42a50ca0d16261c1ca4742d78fd99c9e7fc6ab67fdb3a53909ff7f786ce0                                                                                      |
| Función en el caso         | Evidencia esencial para analizar telemetría CoAP, órdenes remotas, recursos domóticos y actividad específica del ecosistema SmartHome de la vivienda. |
| Observaciones              | La evidencia se presenta como captura de tráfico de red y su integridad puede verificarse mediante el hash SHA256 aportado.                           |

### Evidencia 15: Archivo SHV-E250S_Physical_20170718_CACHE.mdf del smartphone del marido

| Campo                      | Valor                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificador de evidencia | EVD-015                                                                                                                                                |
| Tipo de evidencia          | Partición de adquisición física de dispositivo móvil                                                                                                   |
| Nombre del archivo         | SHV-E250S_Physical_20170718_CACHE.mdf                                                                                                                  |
| Formato asociado           | MDF                                                                                                                                                    |
| Hash SHA256                | 260a0c26ba37da4c432864b55011682673848e29a40a0ed58b6fe05c42f8d649                                                                                       |
| Función en el caso         | Evidencia relevante para el análisis técnico del terminal del marido y de los artefactos asociados a su uso.                                           |
| Observaciones              | La evidencia se presenta como partición de adquisición física de dispositivo móvil y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 16: Archivo SHV-E250S_Physical_20170718_EFS.mdf del smartphone del marido

| Campo                      | Valor                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificador de evidencia | EVD-016                                                                                                                                                |
| Tipo de evidencia          | Partición de adquisición física de dispositivo móvil                                                                                                   |
| Nombre del archivo         | SHV-E250S_Physical_20170718_EFS.mdf                                                                                                                    |
| Formato asociado           | MDF                                                                                                                                                    |
| Hash SHA256                | b5edeacf9433e743c9bf5233868f61a921e2d7ad9a02ff745affdac3c4834955                                                                                       |
| Función en el caso         | Evidencia relevante para el análisis técnico del terminal del marido y de los artefactos asociados a su uso.                                           |
| Observaciones              | La evidencia se presenta como partición de adquisición física de dispositivo móvil y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 17: Archivo SHV-E250S_Physical_20170718_HIDDEN.mdf del smartphone del marido

| Campo                      | Valor                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificador de evidencia | EVD-017                                                                                                                                                |
| Tipo de evidencia          | Partición de adquisición física de dispositivo móvil                                                                                                   |
| Nombre del archivo         | SHV-E250S_Physical_20170718_HIDDEN.mdf                                                                                                                 |
| Formato asociado           | MDF                                                                                                                                                    |
| Hash SHA256                | 12d1ba5aceb78efa65a8b7af1259441ff0be0de3478b8314300920cbc37e25cc                                                                                       |
| Función en el caso         | Evidencia relevante para el análisis técnico del terminal del marido y de los artefactos asociados a su uso.                                           |
| Observaciones              | La evidencia se presenta como partición de adquisición física de dispositivo móvil y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 18: Archivo SHV-E250S_Physical_20170718_RADIO.mdf del smartphone del marido

| Campo                      | Valor                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificador de evidencia | EVD-018                                                                                                                                                |
| Tipo de evidencia          | Partición de adquisición física de dispositivo móvil                                                                                                   |
| Nombre del archivo         | SHV-E250S_Physical_20170718_RADIO.mdf                                                                                                                  |
| Formato asociado           | MDF                                                                                                                                                    |
| Hash SHA256                | 2b61618e80c707db8b7f35881e289175fb618570b547209fa9812ce3a3325317                                                                                       |
| Función en el caso         | Evidencia relevante para el análisis técnico del terminal del marido y de los artefactos asociados a su uso.                                           |
| Observaciones              | La evidencia se presenta como partición de adquisición física de dispositivo móvil y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 19: Archivo SHV-E250S_Physical_20170718_SYSTEM.mdf del smartphone del marido

| Campo                      | Valor                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificador de evidencia | EVD-019                                                                                                                                                |
| Tipo de evidencia          | Partición de adquisición física de dispositivo móvil                                                                                                   |
| Nombre del archivo         | SHV-E250S_Physical_20170718_SYSTEM.mdf                                                                                                                 |
| Formato asociado           | MDF                                                                                                                                                    |
| Hash SHA256                | 9c53cfa7063eeb08f7666626d5d883dd8283509eeee6d3b0057eecfa20669b17                                                                                       |
| Función en el caso         | Evidencia relevante para el análisis técnico del terminal del marido y de los artefactos asociados a su uso.                                           |
| Observaciones              | La evidencia se presenta como partición de adquisición física de dispositivo móvil y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 20: Archivo SHV-E250S_Physical_20170718_TOMBSTONES.mdf del smartphone del marido

| Campo                      | Valor                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificador de evidencia | EVD-020                                                                                                                                                |
| Tipo de evidencia          | Partición de adquisición física de dispositivo móvil                                                                                                   |
| Nombre del archivo         | SHV-E250S_Physical_20170718_TOMBSTONES.mdf                                                                                                             |
| Formato asociado           | MDF                                                                                                                                                    |
| Hash SHA256                | 14194c53217e71e118f2245e7364c3ec7b04e9c6bc7a9f1071e1e920b009459b                                                                                       |
| Función en el caso         | Evidencia relevante para el análisis técnico del terminal del marido y de los artefactos asociados a su uso.                                           |
| Observaciones              | La evidencia se presenta como partición de adquisición física de dispositivo móvil y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 21: Archivo SHV-E250S_Physical_20170718_USERDATA.mdf del smartphone del marido

| Campo                      | Valor                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificador de evidencia | EVD-021                                                                                                                                                |
| Tipo de evidencia          | Partición de adquisición física de dispositivo móvil                                                                                                   |
| Nombre del archivo         | SHV-E250S_Physical_20170718_USERDATA.mdf                                                                                                               |
| Formato asociado           | MDF                                                                                                                                                    |
| Hash SHA256                | ae38cbb62233cadd820b0660e8ae70ea7f0fce67630a498fed88daac9160a6f                                                                                        |
| Función en el caso         | Evidencia relevante para el análisis técnico del terminal del marido y de los artefactos asociados a su uso.                                           |
| Observaciones              | La evidencia se presenta como partición de adquisición física de dispositivo móvil y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 22: Archivo SHV-E250L_Physical_20170717_EFS.mdf del smartphone de la víctima

| Campo                      | Valor                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificador de evidencia | EVD-022                                                                                                                                                |
| Tipo de evidencia          | Partición de adquisición física de dispositivo móvil                                                                                                   |
| Nombre del archivo         | SHV-E250L_Physical_20170717_EFS.mdf                                                                                                                    |
| Formato asociado           | MDF                                                                                                                                                    |
| Hash SHA256                | eefae2ca8da161dd115ebf29a81611cb7a1879563befdd67919cb6b859845aa3                                                                                       |
| Función en el caso         | Evidencia clave para recuperar actividad personal de la víctima, cronología de uso del terminal y artefactos asociados a los hechos.                   |
| Observaciones              | La evidencia se presenta como partición de adquisición física de dispositivo móvil y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 23: Archivo SHV-E250L_Physical_20170717_HIDDEN.mdf del smartphone de la víctima

| Campo                      | Valor                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificador de evidencia | EVD-023                                                                                                                                                |
| Tipo de evidencia          | Partición de adquisición física de dispositivo móvil                                                                                                   |
| Nombre del archivo         | SHV-E250L_Physical_20170717_HIDDEN.mdf                                                                                                                 |
| Formato asociado           | MDF                                                                                                                                                    |
| Hash SHA256                | 01e9df3c7bd977e67320e9ab6643c696a63258bd62c63a5548304d640f79c277                                                                                       |
| Función en el caso         | Evidencia clave para recuperar actividad personal de la víctima, cronología de uso del terminal y artefactos asociados a los hechos.                   |
| Observaciones              | La evidencia se presenta como partición de adquisición física de dispositivo móvil y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 24: Archivo SHV-E250L_Physical_20170717_RADIO.mdf del smartphone de la víctima

| Campo                      | Valor                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificador de evidencia | EVD-024                                                                                                                                                |
| Tipo de evidencia          | Partición de adquisición física de dispositivo móvil                                                                                                   |
| Nombre del archivo         | SHV-E250L_Physical_20170717_RADIO.mdf                                                                                                                  |
| Formato asociado           | MDF                                                                                                                                                    |
| Hash SHA256                | 0694e0af93ffef502891473833e5d089136062e86c6744a8b6be087c0deff944                                                                                       |
| Función en el caso         | Evidencia clave para recuperar actividad personal de la víctima, cronología de uso del terminal y artefactos asociados a los hechos.                   |
| Observaciones              | La evidencia se presenta como partición de adquisición física de dispositivo móvil y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 25: Archivo SHV-E250L_Physical_20170717_SYSTEM.mdf del smartphone de la víctima

| Campo                      | Valor                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificador de evidencia | EVD-025                                                                                                                                                |
| Tipo de evidencia          | Partición de adquisición física de dispositivo móvil                                                                                                   |
| Nombre del archivo         | SHV-E250L_Physical_20170717_SYSTEM.mdf                                                                                                                 |
| Formato asociado           | MDF                                                                                                                                                    |
| Hash SHA256                | 5c36128d09fdc56500ff4831609904d32a6a62c032e976ecfda77d4b3853a68e                                                                                       |
| Función en el caso         | Evidencia clave para recuperar actividad personal de la víctima, cronología de uso del terminal y artefactos asociados a los hechos.                   |
| Observaciones              | La evidencia se presenta como partición de adquisición física de dispositivo móvil y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 26: Archivo SHV-E250L_Physical_20170717_TOMBSTONES.mdf del smartphone de la víctima

| Campo                      | Valor                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificador de evidencia | EVD-026                                                                                                                                                |
| Tipo de evidencia          | Partición de adquisición física de dispositivo móvil                                                                                                   |
| Nombre del archivo         | SHV-E250L_Physical_20170717_TOMBSTONES.mdf                                                                                                             |
| Formato asociado           | MDF                                                                                                                                                    |
| Hash SHA256                | 4cc491cc501395871947b98f888c9413d77f3a16eca43a911716ad3a36eeb07                                                                                        |
| Función en el caso         | Evidencia clave para recuperar actividad personal de la víctima, cronología de uso del terminal y artefactos asociados a los hechos.                   |
| Observaciones              | La evidencia se presenta como partición de adquisición física de dispositivo móvil y su integridad puede verificarse mediante el hash SHA256 aportado. |

### Evidencia 27: Archivo SHV-E250L_Physical_20170717_USERDATA.mdf del smartphone de la víctima

| Campo                      | Valor                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Identificador de evidencia | EVD-027                                                                                                                                                |
| Tipo de evidencia          | Partición de adquisición física de dispositivo móvil                                                                                                   |
| Nombre del archivo         | SHV-E250L_Physical_20170717_USERDATA.mdf                                                                                                               |
| Formato asociado           | MDF                                                                                                                                                    |
| Hash SHA256                | 1640a9e0ab2d3f235c4d1280fdc1c12b5998648fc942b12012de393d0a74ea65                                                                                       |
| Función en el caso         | Evidencia clave para recuperar actividad personal de la víctima, cronología de uso del terminal y artefactos asociados a los hechos.                   |
| Observaciones              | La evidencia se presenta como partición de adquisición física de dispositivo móvil y su integridad puede verificarse mediante el hash SHA256 aportado. |

## ANEXO Y: Hallazgos

### Hallazgos de la evidencia de red SmartHome

#### Comunicación IoT continua entre los nodos 203.253.250.34 y 203.253.250.32

| Campo                           | Descripción                                                                                                                                      |
| :------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-001                                                                                                                                            |
| **Evidencia**                   | EVD-013 `Trafico_SmartHome_PorIP.pcap` y EVD-014 `Tráfico_SmartHome_PorCOAP.pcap`                                                               |
| **Hallazgo principal**          | Se identificó una comunicación IoT continua y dominante entre las direcciones IP `203.253.250.34` y `203.253.250.32` durante toda la captura. |
| **Indicador de compromiso**     | Concentración de `4830` paquetes CoAP, de los cuales `4828` pertenecen a la conversación principal entre ambos nodos.                           |
| **Técnica observada**           | Análisis de conversaciones, endpoints y jerarquía de protocolos en Wireshark/tshark.                                                           |
| **Archivo o recurso implicado** | `Trafico_SmartHome_PorIP.pcap`, `Tráfico_SmartHome_PorCOAP.pcap`                                                                                |
| **Evidencia del ataque**        | La intensidad y continuidad del intercambio muestran un ecosistema domótico activo con dos nodos principales claramente definidos.              |
| **Resultado del análisis**      | Se documenta el núcleo de comunicaciones del entorno IoT examinado y la existencia de telemetría sostenida durante toda la ventana temporal.    |
| **Impacto forense**             | Alto, por su utilidad para contextualizar la actividad digital del domicilio.                                                                   |

#### Identificación del cliente IoT `DollHouse_Secu5`

| Campo                           | Descripción                                                                                                                                      |
| :------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-002                                                                                                                                            |
| **Evidencia**                   | EVD-013 `Trafico_SmartHome_PorIP.pcap`                                                                                                           |
| **Hallazgo principal**          | Se localizaron peticiones HTTP asociadas a la ruta `/v1.0/clients/DollHouse_Secu5/...`, vinculando el tráfico a un cliente IoT identificado.  |
| **Indicador de compromiso**     | Presencia del identificador `DollHouse_Secu5` en peticiones HTTP observadas en la captura por IP.                                              |
| **Técnica observada**           | Análisis de peticiones HTTP y correlación con actividad CoAP.                                                                                   |
| **Archivo o recurso implicado** | `Trafico_SmartHome_PorIP.pcap`                                                                                                                   |
| **Evidencia del ataque**        | El identificador sitúa la actividad de red dentro de un ecosistema domótico gestionado y no de tráfico IP genérico.                           |
| **Resultado del análisis**      | Se acredita la presencia de un cliente IoT concreto dentro de la infraestructura investigada.                                                   |
| **Impacto forense**             | Alto, por su valor para asociar tráfico y recursos domóticos concretos.                                                                         |

#### Cuatro flujos CoAP periódicos en texto claro

| Campo                           | Descripción                                                                                                                                                 |
| :------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-003                                                                                                                                                       |
| **Evidencia**                   | EVD-014 `Tráfico_SmartHome_PorCOAP.pcap`                                                                                                                    |
| **Hallazgo principal**          | Se detectaron cuatro flujos CoAP recurrentes asociados a los puertos origen `1024`, `1150`, `1223` y `15684`, con cargas transmitidas en texto claro.    |
| **Indicador de compromiso**     | Repetición estable de flujos CoAP y observación directa de cargas sin cifrado de aplicación.                                                               |
| **Técnica observada**           | Análisis manual de conversaciones UDP/CoAP, filtrado por puertos y revisión de cargas visibles.                                                            |
| **Archivo o recurso implicado** | `Tráfico_SmartHome_PorCOAP.pcap`                                                                                                                            |
| **Evidencia del ataque**        | El tráfico revela monitorización y control de múltiples fuentes lógicas del entorno doméstico sin ocultación por cifrado de aplicación.                    |
| **Resultado del análisis**      | Se documenta la existencia de telemetría periódica y diferenciada, aunque no es posible asignar cada flujo a un sensor físico concreto solo con los PCAP. |
| **Impacto forense**             | Medio-alto, por su utilidad para entender la arquitectura lógica del sistema IoT.                                                                           |

#### Cambio remoto de estado sobre el recurso `/3201/0/5550`

| Campo                           | Descripción                                                                                                                                                      |
| :------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-004                                                                                                                                                            |
| **Evidencia**                   | EVD-013 `Trafico_SmartHome_PorIP.pcap` y EVD-014 `Tráfico_SmartHome_PorCOAP.pcap`                                                                               |
| **Hallazgo principal**          | Se identificó una secuencia `HTTP PUT` seguida de `CoAP PUT` sobre `/3201/0/5550`, confirmada por respuesta `2.04 Changed`.                                   |
| **Indicador de compromiso**     | Secuencia de cambio de estado a las `09:13:17 UTC` sobre un recurso LwM2M asociado a `Digital Output`.                                                         |
| **Técnica observada**           | Correlación temporal entre peticiones HTTP, traducción a CoAP y respuesta del dispositivo.                                                                      |
| **Archivo o recurso implicado** | `/v1.0/clients/DollHouse_Secu5/3201/0/5550` y `/3201/0/5550`                                                                                                     |
| **Evidencia del ataque**        | La respuesta `2.04 Changed` confirma que no se trata de telemetría pasiva, sino de una orden remota efectiva sobre un recurso domótico.                        |
| **Resultado del análisis**      | Se documenta un cambio remoto confirmado sobre un recurso de salida digital en la franja temporal analizada.                                                    |
| **Impacto forense**             | Crítico, por representar una acción efectiva sobre el entorno inteligente de la vivienda.                                                                        |

#### Cambio remoto de estado sobre el recurso `/3312/1/5850`

| Campo                           | Descripción                                                                                                                                                    |
| :------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-005                                                                                                                                                          |
| **Evidencia**                   | EVD-013 `Trafico_SmartHome_PorIP.pcap` y EVD-014 `Tráfico_SmartHome_PorCOAP.pcap`                                                                             |
| **Hallazgo principal**          | Se identificó una secuencia `HTTP PUT` seguida de `CoAP PUT` sobre `/3312/1/5850`, confirmada por respuesta `2.04 Changed`.                                 |
| **Indicador de compromiso**     | Secuencia de cambio de estado a las `09:20:26 UTC` sobre un recurso LwM2M asociado a `Power Control On/Off`.                                                 |
| **Técnica observada**           | Correlación temporal entre peticiones HTTP, traducción a CoAP y respuesta del dispositivo.                                                                    |
| **Archivo o recurso implicado** | `/v1.0/clients/DollHouse_Secu5/3312/1/5850` y `/3312/1/5850`                                                                                                   |
| **Evidencia del ataque**        | La respuesta `2.04 Changed` confirma una orden remota efectiva de encendido o apagado sobre un recurso del ecosistema domótico.                              |
| **Resultado del análisis**      | Se documenta un segundo cambio remoto confirmado y distinto del anterior, compatible con control efectivo de dispositivos conectados.                         |
| **Impacto forense**             | Crítico, por su valor probatorio en la reconstrucción de acciones remotas sobre el domicilio.                                                                 |

#### Exposición exterior del servicio CoAP y descubrimiento remoto

| Campo                           | Descripción                                                                                                                                          |
| :------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-006                                                                                                                                                |
| **Evidencia**                   | EVD-013 `Trafico_SmartHome_PorIP.pcap` y EVD-014 `Tráfico_SmartHome_PorCOAP.pcap`                                                                   |
| **Hallazgo principal**          | El nodo `203.253.250.32` respondió a una petición externa `GET /.well-known/core`, acreditando que el servicio CoAP estaba públicamente visible.   |
| **Indicador de compromiso**     | Petición desde `2.105.13.142` a las `09:51:08 UTC` con respuesta `2.05 Content`.                                                                    |
| **Técnica observada**           | Análisis de tráfico CoAP entrante y respuesta del servicio.                                                                                          |
| **Archivo o recurso implicado** | `/.well-known/core`                                                                                                                                  |
| **Evidencia del ataque**        | La respuesta válida a una consulta estándar de descubrimiento demuestra capacidad de enumeración remota de recursos expuestos.                      |
| **Resultado del análisis**      | Se acredita una superficie real de exposición del ecosistema IoT a interacción externa.                                                             |
| **Impacto forense**             | Muy alto, por su relación con posibles accesos o reconocimientos remotos sobre la infraestructura doméstica.                                        |

#### Sondeos externos y respuestas de rechazo desde `203.253.250.32`

| Campo                           | Descripción                                                                                                                                         |
| :------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-007                                                                                                                                               |
| **Evidencia**                   | EVD-013 `Trafico_SmartHome_PorIP.pcap`                                                                                                              |
| **Hallazgo principal**          | Se observaron sondeos o intentos de conexión desde Internet hacia `203.253.250.32`, con respuestas `TCP RST, ACK` e `ICMP Destination unreachable`. |
| **Indicador de compromiso**     | Tráfico dirigido a puertos como `23/tcp`, `22/tcp`, `80/tcp`, `53/udp`, `123/udp`, `3306/tcp` y `3389/tcp`.                                       |
| **Técnica observada**           | Revisión de conversaciones TCP/UDP e inspección de respuestas de rechazo.                                                                          |
| **Archivo o recurso implicado** | `Trafico_SmartHome_PorIP.pcap`                                                                                                                      |
| **Evidencia del ataque**        | Los intentos externos y las respuestas de rechazo muestran que el nodo era visible o accesible desde Internet.                                     |
| **Resultado del análisis**      | Se documenta exposición de red real, aunque sin prueba directa de explotación exitosa en las capturas examinadas.                                  |
| **Impacto forense**             | Alto, por su utilidad en la evaluación del riesgo de interacción remota no deseada.                                                                |

#### Actividad saliente compatible con mantenimiento mediante `rkhunter`

| Campo                           | Descripción                                                                                                                                       |
| :------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Identificador**               | H-008                                                                                                                                             |
| **Evidencia**                   | EVD-013 `Trafico_SmartHome_PorIP.pcap`                                                                                                            |
| **Hallazgo principal**          | El nodo `203.253.250.32` resolvió `rkhunter.sourceforge.net` y descargó varios ficheros mediante `Wget/1.14 (linux-gnu)`.                      |
| **Indicador de compromiso**     | Consultas DNS a `210.115.225.11` y descargas HTTP entre `09:38:07 UTC` y `09:38:09 UTC`.                                                        |
| **Técnica observada**           | Análisis de tráfico DNS y HTTP saliente.                                                                                                          |
| **Archivo o recurso implicado** | `rkhunter.sourceforge.net`, `mirrors.dat`, `programs_bad.dat`, `backdoorports.dat`, `suspscan.dat`, `i18n.ver`                                  |
| **Evidencia del ataque**        | La secuencia es compatible con actualización o verificación de seguridad del sistema, no con mera navegación casual.                             |
| **Resultado del análisis**      | Se documenta actividad de mantenimiento o comprobación del sistema dentro de la ventana temporal estudiada.                                       |
| **Impacto forense**             | Medio, por su valor contextual sobre el tipo de host y su comportamiento operativo.                                                              |

### Hallazgos de la evidencia del router Google OnHub

#### Presencia de un dispositivo en la red de invitados `br-guest`

| Campo                           | Descripción                                                                                                                                                 |
| :------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-009                                                                                                                                                       |
| **Evidencia**                   | EVD-002 `InformeDiagnosticoOnHub`                                                                                                                           |
| **Hallazgo principal**          | Se identificó actividad de un dispositivo con IP `192.168.1.167` en la interfaz de red de invitados `br-guest`.                                          |
| **Indicador de compromiso**     | Registro de actividad en la red segmentada de invitados dentro del diagnóstico del router.                                                                 |
| **Técnica observada**           | Revisión de configuración e interfaces de red en el informe de diagnóstico del OnHub.                                                                      |
| **Archivo o recurso implicado** | `InformeDiagnosticoOnHub`                                                                                                                                   |
| **Evidencia del ataque**        | La presencia de actividad en `br-guest` introduce un elemento adicional en el entorno de comunicaciones del domicilio.                                     |
| **Resultado del análisis**      | Se documenta la existencia de al menos un dispositivo activo en la red de invitados, extremo relevante para la reconstrucción del ecosistema conectado.   |
| **Impacto forense**             | Alto, por su utilidad para contextualizar accesos y segmentación de red dentro de la vivienda.                                                             |

#### Configuración manual del DNS `210.115.225.11` en el router

| Campo                           | Descripción                                                                                                                                                     |
| :------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-010                                                                                                                                                           |
| **Evidencia**                   | EVD-002 `InformeDiagnosticoOnHub` y EVD-013 `Trafico_SmartHome_PorIP.pcap`                                                                                     |
| **Hallazgo principal**          | El router tenía configurado manualmente el servidor DNS `210.115.225.11`, coincidente con el observado en el tráfico saliente del SmartHome.                 |
| **Indicador de compromiso**     | Coincidencia entre la configuración del router y las consultas DNS realizadas por `203.253.250.32` para resolver `rkhunter.sourceforge.net`.                 |
| **Técnica observada**           | Revisión de configuración de DNS y correlación con evidencia de tráfico de red.                                                                                |
| **Archivo o recurso implicado** | `InformeDiagnosticoOnHub`, `Trafico_SmartHome_PorIP.pcap`                                                                                                      |
| **Evidencia del ataque**        | La coincidencia técnica vincula la configuración de infraestructura con la actividad efectivamente registrada en red.                                          |
| **Resultado del análisis**      | Se acredita una correlación sólida entre la configuración DNS del router y el comportamiento de uno de los nodos principales del ecosistema IoT.              |
| **Impacto forense**             | Alto, por su valor para conectar la infraestructura física de red con los eventos observados en los PCAP.                                                     |

#### Actividad de la SmartTV en el intervalo aproximado entre las 15:01 y las 15:17

| Campo                           | Descripción                                                                                                                                                   |
| :------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Identificador**               | H-011                                                                                                                                                         |
| **Evidencia**                   | EVD-002 `InformeDiagnosticoOnHub` y EVD-012 `kodi.log`                                                                                                       |
| **Hallazgo principal**          | El análisis del router sitúa actividad asociada a la SmartTV basada en Raspberry Pi entre las 15:01 y las 15:17, seguida de una interrupción brusca.      |
| **Indicador de compromiso**     | Coincidencia temporal entre la actividad registrada en el OnHub y la cronología reconstruida a partir del `kodi.log`.                                       |
| **Técnica observada**           | Correlación temporal entre informe de diagnóstico de router y log de Kodi.                                                                                   |
| **Archivo o recurso implicado** | `InformeDiagnosticoOnHub`, `kodi.log`                                                                                                                        |
| **Evidencia del ataque**        | La convergencia entre ambas fuentes delimita una franja temporal concreta de interés analítico.                                                              |
| **Resultado del análisis**      | Se refuerza la reconstrucción cronológica de la actividad multimedia en el domicilio.                                                                         |
| **Impacto forense**             | Muy alto, por su utilidad para fijar una secuencia temporal consistente entre distintas evidencias.                                                          |

### Hallazgos de la evidencia de la Raspberry Pi / Kodi

#### Reproducción de YouTube en lugar de una película

| Campo                           | Descripción                                                                                                                                                  |
| :------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-012                                                                                                                                                        |
| **Evidencia**                   | EVD-012 `kodi.log`                                                                                                                                           |
| **Hallazgo principal**          | El registro de Kodi muestra uso del plugin de YouTube y no reproducción de una película local o de una plataforma de cine.                                |
| **Indicador de compromiso**     | URLs de YouTube con parámetros `mt` y `dur`, asociadas a la sesión de reproducción analizada.                                                               |
| **Técnica observada**           | Análisis del log de Kodi y conversión temporal de timestamps embebidos en URLs.                                                                             |
| **Archivo o recurso implicado** | `kodi.log`                                                                                                                                                   |
| **Evidencia del ataque**        | El contenido reproducido contradice la afirmación de que se estaba viendo una “película” en sentido estricto.                                              |
| **Resultado del análisis**      | Se documenta una discrepancia objetiva entre la actividad multimedia registrada y la versión aportada por el marido.                                        |
| **Impacto forense**             | Crítico, por su relación directa con la credibilidad de la reconstrucción de hechos.                                                                        |

#### Cese manual de la actividad multimedia a las 15:17:47 (UTC+9)

| Campo                           | Descripción                                                                                                                                                  |
| :------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-013                                                                                                                                                        |
| **Evidencia**                   | EVD-012 `kodi.log`                                                                                                                                           |
| **Hallazgo principal**          | El segundo vídeo reproducido fue cerrado manualmente a las `15:17:47 (UTC+9)`, aunque su duración total era de aproximadamente 56 minutos.                 |
| **Indicador de compromiso**     | Entrada `CVideoPlayer::CloseFile()` y discrepancia entre la duración teórica del vídeo y el tiempo real de reproducción.                                   |
| **Técnica observada**           | Análisis de secuencia de reproducción y correlación con metadatos temporales del log.                                                                       |
| **Archivo o recurso implicado** | `kodi.log`                                                                                                                                                   |
| **Evidencia del ataque**        | La interrupción voluntaria de la actividad delimita el final de la interacción con la SmartTV antes del aviso al 112.                                      |
| **Resultado del análisis**      | Se documenta el abandono o cierre manual de la sesión multimedia mucho antes de la llamada de emergencia.                                                   |
| **Impacto forense**             | Crítico, por su valor en la reconstrucción minuto a minuto de la secuencia de hechos.                                                                       |

#### Vacío temporal de aproximadamente 13 minutos entre el fin de la TV y el aviso al 112

| Campo                           | Descripción                                                                                                                                                     |
| :------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-014                                                                                                                                                           |
| **Evidencia**                   | EVD-012 `kodi.log` y enunciado del caso                                                                                                                         |
| **Hallazgo principal**          | Existe un intervalo aproximado de trece minutos entre el fin de la actividad de Kodi a las `15:17:47 (UTC+9)` y la llamada al `112` a las `15:31 (UTC+9)`. |
| **Indicador de compromiso**     | Diferencia temporal entre el log de cierre del vídeo y la hora del aviso de emergencia recogida en el enunciado.                                               |
| **Técnica observada**           | Correlación cronológica entre log del sistema multimedia y línea temporal del caso.                                                                             |
| **Archivo o recurso implicado** | `kodi.log`                                                                                                                                                       |
| **Evidencia del ataque**        | La franja no explicada constituye un hueco temporal relevante para la reconstrucción del incidente.                                                             |
| **Resultado del análisis**      | Se documenta una discrepancia temporal significativa entre la actividad registrada y la secuencia declarada de los hechos.                                      |
| **Impacto forense**             | Muy alto, por su capacidad para cuestionar o matizar la versión de los acontecimientos.                                                                         |

### Hallazgos de la evidencia del smartphone del marido

#### Uso de la aplicación Kore a las 15:04:52 (UTC+9)

| Campo                           | Descripción                                                                                                                                                |
| :------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-015                                                                                                                                                      |
| **Evidencia**                   | EVD-021 `SHV-E250S_Physical_20170718_USERDATA.mdf`                                                                                                         |
| **Hallazgo principal**          | El historial de uso del terminal del marido registra la aplicación `Kore` (`org.xbmc.kore`) con último uso el `17 de julio de 2017 a las 15:04:52 (UTC+9)`. |
| **Indicador de compromiso**     | Marca temporal de último uso de la aplicación de control remoto de Kodi/XBMC.                                                                             |
| **Técnica observada**           | Análisis forense del historial de uso de aplicaciones mediante Autopsy.                                                                                    |
| **Archivo o recurso implicado** | `SHV-E250S_Physical_20170718_USERDATA.mdf`                                                                                                                 |
| **Evidencia del ataque**        | La actividad del mando remoto sitúa al terminal del marido interactuando con el sistema multimedia durante la franja crítica.                             |
| **Resultado del análisis**      | Se acredita una interacción técnica con Kodi inmediatamente antes de la reproducción registrada en la Raspberry Pi.                                        |
| **Impacto forense**             | Crítico, por la correlación directa entre el teléfono del marido y la SmartTV.                                                                            |

#### Vinculación Bluetooth del terminal del marido con dispositivos del ecosistema doméstico

| Campo                           | Descripción                                                                                                                                                  |
| :------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-016                                                                                                                                                        |
| **Evidencia**                   | EVD-021 `SHV-E250S_Physical_20170718_USERDATA.mdf`                                                                                                           |
| **Hallazgo principal**          | El terminal del marido conserva registros Bluetooth de dispositivos relevantes del domicilio, incluida la víctima, el Echo, auriculares y otros equipos.  |
| **Indicador de compromiso**     | Presencia de `Betty (SHV-E250L)`, `Echo-2W5`, `LG HBS900` y `MI1A` en el archivo `bt_config.xml`.                                                         |
| **Técnica observada**           | Análisis de artefactos Bluetooth emparejados o detectados por el sistema.                                                                                    |
| **Archivo o recurso implicado** | `SHV-E250S_Physical_20170718_USERDATA.mdf`                                                                                                                   |
| **Evidencia del ataque**        | Los emparejamientos documentan proximidad tecnológica y relación funcional con varios elementos del ecosistema investigado.                                 |
| **Resultado del análisis**      | Se acredita la vinculación del terminal del marido con dispositivos clave del domicilio inteligente.                                                         |
| **Impacto forense**             | Alto, por su valor para contextualizar el ecosistema técnico y las relaciones entre dispositivos.                                                            |

### Hallazgos de la evidencia del smartphone de la víctima

#### Configuración horaria en Asia/Seúl en el terminal de la víctima

| Campo                           | Descripción                                                                                                                                         |
| :------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-017                                                                                                                                               |
| **Evidencia**                   | EVD-027 `SHV-E250L_Physical_20170717_USERDATA.mdf`                                                                                                  |
| **Hallazgo principal**          | El terminal de la víctima presenta una configuración regional inconsistente, con idioma en inglés y zona horaria activa `Asia/Seoul (KST)`.       |
| **Indicador de compromiso**     | Persistencia de la zona horaria coreana en la configuración del sistema.                                                                            |
| **Técnica observada**           | Revisión de parámetros del sistema y configuración regional del dispositivo.                                                                        |
| **Archivo o recurso implicado** | `SHV-E250L_Physical_20170717_USERDATA.mdf`                                                                                                          |
| **Evidencia del ataque**        | La configuración horaria es relevante para interpretar correctamente la cronología y para correlacionarla con otras evidencias del caso.           |
| **Resultado del análisis**      | Se documenta una referencia temporal coreana coherente con otros elementos técnicos del entorno.                                                    |
| **Impacto forense**             | Alto, por su importancia para la interpretación de marcas de tiempo y correlaciones temporales.                                                     |

### Hallazgos de la evidencia del Amazon Echo Alexa

#### Registro de una discusión verbal en torno a las 15:12 (UTC+9)

| Campo                           | Descripción                                                                                                                                                     |
| :------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-018                                                                                                                                                           |
| **Evidencia**                   | EVD-001 `Alexa.zip`                                                                                                                                             |
| **Hallazgo principal**          | El historial y los audios analizados del Amazon Echo sitúan una interacción verbal compatible con discusión alrededor de las `15:12 (UTC+9)` del 17 de julio. |
| **Indicador de compromiso**     | Actividad del dispositivo a las `3:12 PM` y fragmentos de audio con expresiones de confrontación en los audios 7 y 8.                                         |
| **Técnica observada**           | Revisión de historial de actividad y análisis de audios con mejora de inteligibilidad mediante Audacity.                                                       |
| **Archivo o recurso implicado** | `Alexa.zip`                                                                                                                                                     |
| **Evidencia del ataque**        | La actividad del Echo documenta una interacción verbal en el interior de la vivienda dentro de la franja crítica del caso.                                     |
| **Resultado del análisis**      | Se obtienen indicios relevantes de una discusión o confrontación en el domicilio poco antes del aviso de emergencia.                                            |
| **Impacto forense**             | Crítico, por su relación temporal directa con el periodo central de los hechos.                                                                                 |

#### Presencia de una segunda voz masculina no coincidente con la del resto de audios

| Campo                           | Descripción                                                                                                                                                      |
| :------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Identificador**               | H-019                                                                                                                                                            |
| **Evidencia**                   | EVD-001 `Alexa.zip`                                                                                                                                              |
| **Hallazgo principal**          | En uno de los audios del Amazon Echo se aprecia una voz masculina cuyo tono no coincide con el del varón presente en el resto de grabaciones revisadas.       |
| **Indicador de compromiso**     | Diferencia tonal apreciada en el audio 1 respecto de las demás voces masculinas identificadas en el historial de audios.                                       |
| **Técnica observada**           | Análisis comparativo de audio y contextualización temporal de grabaciones.                                                                                       |
| **Archivo o recurso implicado** | `Alexa.zip`                                                                                                                                                      |
| **Evidencia del ataque**        | La presencia de una voz masculina adicional introduce la posibilidad de otra persona masculina en el entorno doméstico analizado.                               |
| **Resultado del análisis**      | Se documenta un indicio acústico compatible con la intervención o presencia de un tercero, sin que el material revisado permita una atribución personal cerrada. |
| **Impacto forense**             | Muy alto, por su potencial relevancia para la identificación de personas presentes en la vivienda.                                                              |
