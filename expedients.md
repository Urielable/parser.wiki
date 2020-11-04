# Expedients:

### Find expedient

Method: **POST**

Endpoint: `api/v1/expedients`

In: 

```json
{
    "expedient": {
        "uri": "https://www.poderjudicialvirtual.com/df-hernandez-rosales-raul--maria-del-socorro-estrada"
    }
}
```
Example:

```bash
curl --location --request POST 'api.jasper-project.online/api/v1/expedients' \
--header 'Content-Type: application/json' \
--data-raw '{
    "expedient": {
        "uri": "https://www.poderjudicialvirtual.com/df-hernandez-rosales-raul--maria-del-socorro-estrada"
    }
}'
```

Response:

```json
{
   "expedient":{
      "court":"Juzgado Quinto Familiar De Cuautitlan de Tlalnepantla",
      "author":"Jesus Marcos Sandoval Espinosa",
      "defendant":"Rangel Estrada Maria Del Socorro",
      "summary":"RESUMEN: El Expediente 01995/2016 DIVORCIO INCAUSADO fue promovido  por JESUS MARCOS SANDOVAL ESPINOSA en contra de RANGEL ESTRADA MARIA DEL SOCORRO en  el  Juzgado Quinto Familiar De Cuautitlan  en Tlalnepantla, Estado de México. El Proceso inició el 11 de Noviembre del 2016 y cuenta con  4 Notificaciones.",
      "notifications":[
         {
            "id":19,
            "date":"06 de Diciembre del 2016",
            "description":"AUDIENCIA",
            "expedient_id":4,
            "created_at":"2020-11-03T18:49:01.591-06:00",
            "updated_at":"2020-11-03T18:49:01.591-06:00"
         },
         {
            "id":20,
            "date":"01 de Diciembre del 2016",
            "description":"ACUERDO",
            "expedient_id":4,
            "created_at":"2020-11-03T18:49:01.593-06:00",
            "updated_at":"2020-11-03T18:49:01.593-06:00"
         },
         {
            "id":21,
            "date":"28 de Noviembre del 2016",
            "description":"ACUERDO",
            "expedient_id":4,
            "created_at":"2020-11-03T18:49:01.594-06:00",
            "updated_at":"2020-11-03T18:49:01.594-06:00"
         },
         {
            "id":22,
            "date":"11 de Noviembre del 2016",
            "description":"INICIAL",
            "expedient_id":4,
            "created_at":"2020-11-03T18:49:01.595-06:00",
            "updated_at":"2020-11-03T18:49:01.595-06:00"
         }
      ]
   }
}
```

Error:

```json
{
   "message":"Bloqueo Temporal, intenta con otro expediente."
}
```

### List expedients

Method: **GET**

Endpoint: `api/v1/expedients`

```
Example:

```bash
curl --location --request GET 'api.jasper-project.online/api/v1/expedients'
```

Response:

```json
[
    {
        "id": 1,
        "court": "Juzgado Tercero De Distrito En El Estado De Veracruz de Séptimo Circuito",
        "author": "Juana  Molina Díaz",
        "defendant": "Juana  Molina Díaz",
        "summary": "RESUMEN: El Expediente 193/2020 Amparo indirecto fue promovido  por JUANA  MOLINA DÍAZ en contra de JUANA  MOLINA DÍAZ en  el  Juzgado Tercero De Distrito En El Estado De Veracruz  en Séptimo Circuito, Federal. El Proceso inició el 11 de Marzo del 2020 y cuenta con  13 Notificaciones.",
        "created_at": "2020-11-03T18:34:25.077-06:00",
        "updated_at": "2020-11-03T18:34:25.077-06:00"
    },
    {
        "id": 2,
        "court": "Juzgado Quinto Familiar De Cuautitlan de Tlalnepantla",
        "author": "Jesus Marcos Sandoval Espinosa",
        "defendant": "Rangel Estrada Maria Del Socorro",
        "summary": "RESUMEN: El Expediente 01995/2016 DIVORCIO INCAUSADO fue promovido  por JESUS MARCOS SANDOVAL ESPINOSA en contra de RANGEL ESTRADA MARIA DEL SOCORRO en  el  Juzgado Quinto Familiar De Cuautitlan  en Tlalnepantla, Estado de México. El Proceso inició el 11 de Noviembre del 2016 y cuenta con  4 Notificaciones.",
        "created_at": "2020-11-03T18:46:23.109-06:00",
        "updated_at": "2020-11-03T18:46:23.109-06:00"
    },
    {
        "id": 3,
        "court": "Juzgado Quinto Familiar De Cuautitlan de Tlalnepantla",
        "author": "Jesus Marcos Sandoval Espinosa",
        "defendant": "Rangel Estrada Maria Del Socorro",
        "summary": "RESUMEN: El Expediente 01995/2016 DIVORCIO INCAUSADO fue promovido  por JESUS MARCOS SANDOVAL ESPINOSA en contra de RANGEL ESTRADA MARIA DEL SOCORRO en  el  Juzgado Quinto Familiar De Cuautitlan  en Tlalnepantla, Estado de México. El Proceso inició el 11 de Noviembre del 2016 y cuenta con  4 Notificaciones.",
        "created_at": "2020-11-03T18:47:10.945-06:00",
        "updated_at": "2020-11-03T18:47:10.945-06:00"
    },
    {
        "id": 4,
        "court": "Juzgado Quinto Familiar De Cuautitlan de Tlalnepantla",
        "author": "Jesus Marcos Sandoval Espinosa",
        "defendant": "Rangel Estrada Maria Del Socorro",
        "summary": "RESUMEN: El Expediente 01995/2016 DIVORCIO INCAUSADO fue promovido  por JESUS MARCOS SANDOVAL ESPINOSA en contra de RANGEL ESTRADA MARIA DEL SOCORRO en  el  Juzgado Quinto Familiar De Cuautitlan  en Tlalnepantla, Estado de México. El Proceso inició el 11 de Noviembre del 2016 y cuenta con  4 Notificaciones.",
        "created_at": "2020-11-03T18:49:01.589-06:00",
        "updated_at": "2020-11-03T18:49:01.589-06:00"
    }
]
```

### Show expedient

Method: **GET**

Endpoint: `api/v1/expedients/<id>`

```
Example:

```bash
curl --location --request GET 'api.jasper-project.online/api/v1/expedients/1'
```

Response:

```json

```bash
{
    "expedient": {
        "court": "Juzgado Tercero De Distrito En El Estado De Veracruz de Séptimo Circuito",
        "author": "Juana  Molina Díaz",
        "defendant": "Juana  Molina Díaz",
        "summary": "RESUMEN: El Expediente 193/2020 Amparo indirecto fue promovido  por JUANA  MOLINA DÍAZ en contra de JUANA  MOLINA DÍAZ en  el  Juzgado Tercero De Distrito En El Estado De Veracruz  en Séptimo Circuito, Federal. El Proceso inició el 11 de Marzo del 2020 y cuenta con  13 Notificaciones.",
        "notifications": [
            {
                "id": 1,
                "date": "22 de Octubre del 2020",
                "description": "...Agréguese a los presentes autos para que surta los efectos legales procedentes, el escrito signado por la parte quejosa; en atención a su contenido, téngasele solicitando la consulta de expediente electrónico en el presente asunto.   En ese sentido, se instruye a la analista jurídico del Sistema Integral de Seguimiento de Expedientes adscrita a este órgano de control constitucional, para que conforme a los lineamientos recibidos por las instancias administrativas competentes del Consejo de la Judicatura Federal, realice las acciones técnicas necesarias a fin de habilitar al usuario SandraVM, para que pueda accesar y consultar vía electrónica lo relativo al juicio de amparo en que se actúa.  Asimismo, téngasele proporcionando un número telefónico como medio de comunicación a efecto de poder ser localizada, ello, con motivo de la adopción de las medidas necesarias para preservar la salud e integridad de las personas justiciables y del personal de los órganos jurisdiccionales implementadas en el Acuerdo General 21/2020, del Pleno del Consejo de la Judicatura Federal, relativo al Esquema de Trabajo y Medidas de Contingencia en los Órganos Jurisdiccionales por el Fenómeno de Salud Pública derivado del Virus Covid19.  REQUERIMIENTO CORREO ELECTRÓNICO Y NÚMERO TELEFÓNICO  Tomando en consideración la adopción de las medidas necesarias para preservar la salud e integridad de las personas justiciables y del personal de los órganos jurisdiccionales implementadas en el Acuerdo General 21/2020, del Pleno del Consejo de la Judicatura Federal, relativo al Esquema de Trabajo y Medidas de Contingencia en los Órganos Jurisdiccionales por el Fenómeno de Salud Pública derivado del Virus Covid19, requiérase a las partes a fin de que se sirvan proporcionar un correo electrónico y número telefónico móvil donde se puedan localizar, a fin de que, de ser necesario, se establezca el contacto respectivo, ello de conformidad con los artículos 5, fracción I y 22, fracción II, del acuerdo en comento.  EXHORTO A LAS PARTES PARA QUE TRAMITEN \"JUICIO EN LÍNEA\"  Asimismo, de conformidad con el artículo 22, fracción I y 28, párrafo segundo, del Acuerdo General 21/2020, del Pleno del Consejo de la Judicatura Federal, relativo al Esquema de Trabajo y Medidas de Contingencia en los Órganos Jurisdiccionales por el Fenómeno de Salud Pública derivado del Virus Covid19, se exhorta a las partes a que, de ser posible y tomando en consideración las potenciales dificultades para acceder a las herramientas tecnológicas necesarias para ello, continúen la tramitación del caso mediante el esquema de \"juicio en línea\".  Notifíquese.",
                "expedient_id": 1,
                "created_at": "2020-11-03T18:34:25.079-06:00",
                "updated_at": "2020-11-03T18:34:25.079-06:00"
            },
            {
                "id": 2,
                "date": "21 de Octubre del 2020",
                "description": ".   Vista la certificación de cuenta, se advierte que para esta fecha se encuentra programada la audiencia constitucional; sin embargo, del estado de autos se advierte que el siete de octubre pasado se ordenó la reexpedición de los oficios 3392, 3393 y 3394, dirigidos a las autoridades residentes en Alvarado, Veracruz, mismos que contienen insertos el auto admisorio en el presente juicio constitucional, mediante el cual se les requirió que remitieran sus informes con justificación.  Asimismo, del estado procesal que guarda este juicio de amparo, se advierte que a la fecha no se cuenta con los acuses de recibo de dichos oficios, con los cuales se acredite la notificación de dicho proveído.  En consecuencia, a fin no violar las reglas procedimentales que rigen el juicio de protección de derechos fundamentales y dar oportunidad a que se cumplimente lo anterior, la audiencia constitucional prevista para este día se difiere y se señalan las once horas con veinte minutos del dieciocho de diciembre de dos mil veinte para su celebración....",
                "expedient_id": 1,
                "created_at": "2020-11-03T18:34:25.082-06:00",
                "updated_at": "2020-11-03T18:34:25.082-06:00"
            },
            {
                "id": 3,
                "date": "08 de Octubre del 2020",
                "description": ".   Agréguense a los autos para que surtan los efectos legales procedentes, las piezas postales de cuenta, devueltas por la oficina de correos, las cuales contienen los oficios de notificación 3392, 3393 y 3394, dirigidas a las autoridades responsables con residencia en Alvarado, Veracruz, con las anotaciones de que la oficina estaba cerrada y que no se encontraba nadie en el domicilio.  Por tanto, en cumplimiento al artículo 17 constitucional, en aras de una pronta y expedita administración de la Justicia Federal, reexpídanse dichos oficios para los efectos legales procedentes.  Notifíquese...",
                "expedient_id": 1,
                "created_at": "2020-11-03T18:34:25.083-06:00",
                "updated_at": "2020-11-03T18:34:25.083-06:00"
            },
            {
                "id": 4,
                "date": "06 de Octubre del 2020",
                "description": "Visto el estado de autos, se advierte que las autoridades responsables foráneas, a excepción del Tribunal Unitario Agrario, Distrito 31, residente en Xalapa, Veracruz, no han rendido sus respectivos informes previos, y en autos no obran acuses de los que se advierta que hayan sido notificadas del proveído en el que se les requiere.  Asimismo, agréguense a los autos para que surtan los efectos legales procedentes, las piezas postales de cuenta, devueltas por la oficina de correos, las cuales contienen los oficios de notificación 3385, 3386, 3387, 3397, 3398 y 3399, dirigidas a las autoridades responsables con residencia en Alvarado, Veracruz, con las anotaciones de que la oficina estaba cerrada y que no se encontraba nadie en el domicilio.  Por tanto, en cumplimiento al artículo 17 constitucional, en aras de una pronta y expedita administración de la Justicia Federal, reexpídanse dichos oficios para los efectos legales procedentes.  Por tanto, al no encontrarse debidamente integrado el presente expediente para celebrar la audiencia incidental que debería tener verificativo el día de hoy, se reserva y se señala como nueva fecha para su verificativo las nueve horas con quince minutos del tres de noviembre de dos mil veinte.",
                "expedient_id": 1,
                "created_at": "2020-11-03T18:34:25.084-06:00",
                "updated_at": "2020-11-03T18:34:25.084-06:00"
            },
            {
                "id": 5,
                "date": "02 de Octubre del 2020",
                "description": ".   Con fundamento en el artículo 117 de la Ley de Amparo, se tiene (n) por recibido (s) el (los) informe (s) de cuenta y dese vista a las partes para los efectos legales correspondientes.  Asimismo, téngasele a la responsable señalando como domicilio para oír y recibir notificaciones el que indica en su informe de cuenta y como delegados, en términos del artículo 9 de la ley de la materia, a las personas que menciona en el mismo....",
                "expedient_id": 1,
                "created_at": "2020-11-03T18:34:25.085-06:00",
                "updated_at": "2020-11-03T18:34:25.085-06:00"
            },
            {
                "id": 6,
                "date": "18 de Septiembre del 2020",
                "description": "Con fundamento en el artículo 117 de la Ley de Amparo, se tiene (n) por recibido (s) el (los) informe (s) de cuenta y dese vista a las partes para los efectos legales correspondientes.  Asimismo, téngasele como prueba de la responsable las adjuntas a su informe y que se remiten como justificación de los actos reclamados, las cuales serán tomadas en consideración en el momento procesal oportuno, de conformidad con el artículo 119 de la ley de la materia; asimismo, dado lo manifestado por la autoridad oficiante, en el sentido de que el expediente de origen fue remitido como justificación al informe rendido en el diverso juicio de amparo 135/2020, del índice de este órgano jurisdiccional, la suscrita ordena tenerlo a la vista a efecto de acordar lo procedente, así como al momento de emitir la sentencia correspondiente que en su caso se dicte.  Ahora bien, visto el estado de autos, se advierte que en el proveído admisorio de diez de marzo de dos mil veinte, se reservó de acordar el llamamiento a juicio de la parte tercero interesada que resulte, hasta en tanto rindiese su informe justificado la autoridad señalada como responsable ordenadora, lo cual se surte en la especie, ya que según lo manifestado por la propia autoridad responsable y de acuerdo con el artículo 5o, fracción III, inciso b), les recae el carácter de terceros interesados a Javier Lara Hernández, Comisariado Ejidal del Poblado El Bayo, en el Municipio de Alvarado, Veracruz y Rosa Martha Molina Díaz, pues son contraparte de la promovente del amparo en el juicio agrario de origen.  Es importante señalar que si bien en la demanda de amparo la parte quejosa señaló al referido comisariado como autoridad responsable, en el juicio natural es contraparte de la promovente de amparo, de ahí su carácter de tercero interesado. Lo anterior, al margen de lo que se provea, en su caso, al resolver el asunto, con la finalidad de establecer correctamente las partes en este juicio de garantías.  Ahora bien, respecto del Comisariado Ejidal del Poblado El Bayo, en el Municipio de Alvarado, Veracruz, se advierte del informe de cuenta que está compuesto por el Presidente Hugo Sosa Herrera con domicilio: Calle Bugambilias sin número de la localidad El Bayo, en Alvarado, Veracruz, por la Secretaria Santa Herrera Vera con domicilio en Boulevard Paseo Independencia sin número de la localidad El Bayo, en Alvarado, Veracruz y por el Tesorero Diego Vera Guillén con domicilio en la Avenida Fraternidad número 549 de la colonia Unidad Veracruzana, en Veracruz, Veracruz.  Por su parte, respecto del tercero interesado Javier Lara Hernández, se advierte que tiene su domicilio en la calle Jiménez número 2549, entre Cortes y Canal, zona centro, en Veracruz, Veracruz.  Ahora, de lo actuado en el diverso juicio de amparo en mención, se advierte la imposibilidad que tuvo el fedatario judicial para emplazar a la parte tercero interesado Diego Vera Guillen, en su carácter de Tesorero del Comisariado Ejidal del Poblado El Bayo, en el Municipio de Alvarado, Veracruz, lo cual se tiene como hecho notorio, por tanto, resérvese de acordar lo relativo al llamamiento a juicio de quien corresponda el cargo de Tesorero del citado ente, hasta en tanto los demás integrantes del Comisariado Ejidal del Poblado El Bayo, en el Municipio de Alvarado, Veracruz se encuentren emplazados y en su caso, se requiera información respecto del actual tesorero.  En ese sentido, con fundamento en el numeral 26, fracción I, inciso b) y 27, fracción I, de la Ley de Amparo, con copia de este acuerdo, del auto de inicio y escrito de demanda, emplácese únicamente al tercero interesado Javier Lara Hernández, por conducto de los actuarios adscritos a este órgano jurisdiccional.  En ese contexto, por los restantes integrantes Presidente Hugo Sosa Herrera y Secretaria Santa Herrera Vera, del Comisariado Ejidal del Poblado El Bayo, en el Municipio de Alvarado, Veracruz, ya que sus respectivos domicilios se encuentran fuera del lugar de residencia en este órgano jurisdiccional, con fundamento en lo dispuesto en los artículos 158 de la Ley Orgánica del Poder Judicial de la Federación y 298 del Código Federal de Procedimientos Civiles, aplicado en forma supletoria a la Ley de Amparo, líbrese despacho al Juez Municipal de Alvarado, Veracruz, para que en auxilio de las labores de este órgano jurisdiccional, con copia del auto de diez de marzo de dos mil veinte y del escrito de la demanda, tenga a bien emplazar a dichos terceros interesados; significándoseles que en el mismo acto deberá de hacerle de su conocimiento la hora y fecha señalada para que tenga verificativo la audiencia constitucional, esto es, las diez horas con veinte minutos del veinte de octubre de dos mil veinte.  De igual forma, requiéraseles para que en el acto de la diligencia o en el término de tres días contado a partir del siguiente a aquel en que surta efectos la notificación del presente proveído, informen quién ostenta actualmente el cargo de Tesorero del Comisariado Ejidal del Poblado El Bayo, en el Municipio de Alvarado, Veracruz, así como el domicilio del mismo, a fin de que pueda ser legalmente emplazado al presente juicio...Respecto de la tercero interesada Rosa Martha Molina Díaz en las documentales adjuntas al informe justificado de cuenta, no obra información referente a su domicilio, únicamente se advierte que fue emplazada por edictos al desconocer su domicilio, después de la búsqueda respectiva por la autoridad responsable.  No obstante, se tiene como hecho notorio lo actuado en el diverso juicio 135/2020, del índice de este juzgado, del que se advierte que ante el desconocimiento del domicilio de la citada tercera, con fundamento en el artículo 27, fracción III, inciso b), de la Ley de Amparo, la suscrita requirió a la Administración Desconcentrada de Servicios al Contribuyente de Veracruz \"2\" en esta ciudad; así como al Jefe de la Oficina de Hacienda del Estado en Veracruz, con sede en Veracruz, Veracruz, para que dentro del término de tres días, proporcionen el domicilio actual y correcto de Rosa Martha Molina Díaz; por tanto, a fin de privilegiar la economía procesal, se tomará como domicilio para poder el emplazamiento respectivo, el que proporcionen las autoridades administrativas en sus registros en dicho juicio de amparo.  Finalmente, en torno a lo solicitado por la autoridad oficiante, una vez que este juicio de amparo 193/2020 y el 135/2020 se encuentren en estado de resolución, téngase en cuenta que lo reclamado en ambos asuntos tienen estrecha relación, para efectos de resolverlos de manera conjunta y evitar sentencias contradictorias.",
                "expedient_id": 1,
                "created_at": "2020-11-03T18:34:25.086-06:00",
                "updated_at": "2020-11-03T18:34:25.086-06:00"
            },
            {
                "id": 7,
                "date": "10 de Septiembre del 2020",
                "description": "Ahora, visto el estado de autos, se advierte que las autoridades responsables foráneas, a excepción del Tribunal Unitario Agrario, Distrito 31, residente en Xalapa, Veracruz, no han rendido sus respectivos informes previos, y en autos no obran acuses de los que se advierta que hayan sido notificadas del proveído en el que se les requiere.   Por tanto, al no encontrarse debidamente integrado el presente expediente para celebrar la audiencia incidental que debería tener verificativo el día de hoy, se reserva y se señala como nueva fecha para su verificativo las nueve horas con cuarenta y cinco minutos del cinco de octubre de dos mil veinte.",
                "expedient_id": 1,
                "created_at": "2020-11-03T18:34:25.088-06:00",
                "updated_at": "2020-11-03T18:34:25.088-06:00"
            },
            {
                "id": 8,
                "date": "03 de Septiembre del 2020",
                "description": "...Vista la certificación secretarial que antecede y el estado procesal de autos, se advierte que las labores de todos los órganos del Poder Judicial de la Federación se suspendieron del dieciocho de marzo al dos de agosto de dos mil veinte, debido a la enfermedad grave de atención prioritaria generada por el virus SARS-CoV2 (COVID-19); en ese tenor, se dictaron medidas preventivas en relación a materia de salubridad general para combatir dicho virus, determinadas por el Pleno del Consejo de la Judicatura Federal en los Acuerdos Generales 4/2020 y 6/2020, entre las que determinó suspender labores con la finalidad de mitigar la dispersión y transmisión del referido virus en la comunidad, para disminuir la carga de la enfermedad, sus complicaciones y muertes en la población residente en el territorio nacional, por lo que no corrieron términos, de manera que se privilegió el trabajo a distancia y únicamente presencial en los órganos jurisdiccionales de guardia con la finalidad de que asistiera al personal correspondiente a realizar el trámite de urgente a los asuntos previstos en el artículo 15 de la Ley de Amparo y 48 del Acuerdo General del Consejo de la Judicatura Federal que establece las disposiciones en materia de actividad administrativa de los órganos jurisdiccionales.  Sin embargo, en los Acuerdos Generales 8/2020, 13/2020 y 18/2020 del Pleno de Consejo de la Judicatura Federal, se establecieron diversos lineamientos para las actuaciones judiciales, para así expedirse una impartición de justicia pronta y expedita en los juicios tramitados durante el periodo de suspensión de acuerdo al catálogo de tipo de asuntos a tramitarse que se fue ampliando, así como los juicios promovidos en línea.  Ahora, en el Acuerdo General 21/2020 del Pleno de Consejo de la Judicatura Federal, se determinó la reanudación de plazos y el regreso escalonado de los órganos jurisdiccionales ante la contingencia generada por el virus Covid-19, por lo que al levantarse el tres de agosto de dos mil veinte la suspensión de plazos y términos decretada del dieciocho de marzo al dos de agosto de dos mil veinte, se reanuda el presente incidente de suspensión relativo; por tanto, con el fin de no afectar algún derecho procesal de las partes y evitar posibles reservas futuras, la audiencia incidental previamente señalada se deja insubsistente y se fija como nueva fecha para su verificativo, las nueve horas con treinta y cinco minutos del nueve de septiembre de dos mil veinte.  Por otra parte, con fundamento en los artículos 138 y 140 de la Ley de Amparo, se tiene por recibido el informe de cuenta; con su contenido dese vista a las partes para los efectos legales correspondientes.  \tREQUERIMIENTO CORREO ELECTRÓNICO Y NÚMERO TELEFÓNICO  Tomando en consideración la adopción de las medidas necesarias para preservar la salud e integridad de las personas justiciables y del personal de los órganos jurisdiccionales implementadas en el Acuerdo General 21/2020, del Pleno del Consejo de la Judicatura Federal, relativo al Esquema de Trabajo y Medidas de Contingencia en los Órganos Jurisdiccionales por el Fenómeno de Salud Pública derivado del Virus Covid19, requiérase a las partes a fin de que se sirvan proporcionar un correo electrónico y número telefónico móvil donde se puedan localizar, a fin de que, de ser necesario, se establezca el contacto respectivo, ello de conformidad con los artículos 5, fracción I y 22, fracción II, del acuerdo en comento.  EXHORTO A LAS PARTES PARA QUE TRAMITEN \"JUICIO EN LÍNEA\"  Asimismo, de conformidad con el artículo 22, fracción I y 28, párrafo segundo, del Acuerdo General 21/2020, del Pleno del Consejo de la Judicatura Federal, relativo al Esquema de Trabajo y Medidas de Contingencia en los Órganos Jurisdiccionales por el Fenómeno de Salud Pública derivado del Virus Covid19, se exhorta a las partes a que, de ser posible y tomando en consideración las potenciales dificultades para acceder a las herramientas tecnológicas necesarias para ello, continúen la tramitación del caso mediante el esquema de \"juicio en línea\".  Notifíquese...",
                "expedient_id": 1,
                "created_at": "2020-11-03T18:34:25.089-06:00",
                "updated_at": "2020-11-03T18:34:25.089-06:00"
            },
            {
                "id": 9,
                "date": "01 de Septiembre del 2020",
                "description": "...Vista la certificación secretarial que antecede y el  estado procesal de autos, se advierte que las labores de  todos los órganos del Poder Judicial de la Federación se  suspendieron del dieciocho de marzo al dos de agosto de  dos mil veinte, debido a la enfermedad grave de atención  prioritaria generada por el virus SARS-CoV2 (COVID-19); en  ese tenor, se dictaron medidas preventivas en relación a  materia de salubridad general para combatir dicho virus,  determinadas por el Pleno del Consejo de la Judicatura  Federal en los Acuerdos Generales 4/2020 y 6/2020, entre  las que determinó suspender labores con la finalidad de  mitigar la dispersión y transmisión del referido virus en la  comunidad, para disminuir la carga de la enfermedad, sus  complicaciones y muertes en la población residente en el  territorio nacional, por lo que no corrieron términos, de  manera que se privilegió el trabajo a distancia y únicamente  presencial en los órganos jurisdiccionales de guardia con la  finalidad de que asistiera al personal correspondiente a  realizar el trámite de urgente a los asuntos previstos en el  artículo 15 de la Ley de Amparo y 48 del Acuerdo General  del Consejo de la Judicatura Federal que establece las  disposiciones en materia de actividad administrativa de los  órganos jurisdiccionales.  Sin embargo, en los Acuerdos Generales 8/2020,  13/2020 y 18/2020 del Pleno de Consejo de la Judicatura  Federal, se establecieron diversos lineamientos para las  actuaciones judiciales, para así expedirse una impartición de  justicia pronta y expedita en los juicios tramitados durante el  periodo de suspensión de acuerdo al catálogo de tipo de  asuntos a tramitarse que se fue ampliando, así como los  juicios promovidos en línea.  Ahora, en el Acuerdo General 21/2020 del Pleno de  Consejo de la Judicatura Federal, se determinó la  reanudación de plazos y el regreso escalonado de los  órganos jurisdiccionales ante la contingencia generada por el  virus Covid-19, por lo que al levantarse el tres de agosto de  dos mil veinte la suspensión de plazos y términos decretada  del dieciocho de marzo al dos de agosto de dos mil veinte,  se reanuda el presente juicio de amparo; por tanto, con el  fin de no afectar algún derecho procesal de las partes y  evitar posibles diferimientos futuros, la audiencia  constitucional señalada se deja insubsistente y se fija como  nueva fecha para su verificativo, las diez horas con veinte  minutos del veinte de octubre de dos mil veinte.  Por otro lado, agréguese a los autos para que surta los  efectos legales conducentes, el escrito firmado  electrónicamente por Sandra Vázquez Molina, autorizada  de la parte quejosa; en atención a su solicitud para que se le  autorice consultar el expediente electrónico y se le notifique  22/10/20 12:09:59  70.6a.66.20.63.6a.66.00.00.00.00.00.00.00.00.00.00.00.7b.35  René Antonio Sorcia Galván  por esa vía, dígasele que no es procedente instruir a la  analista jurídico del Sistema Integral de Seguimiento de  Expedientes adscrita a este órgano de control constitucional,  para que realice las acciones técnicas necesarias al  respecto, pues omitió proporcionar su nombre de  usuario, lo cual es necesario para poder autorizarla en el  sistema referido.  No obstante a lo anterior, hágase del conocimiento de  la referida autorizada de la quejosa, que al tener la firma  electrónica (FIREL), puede presentar promociones y  recursos, vía electrónica, a través del Portal de Servicios en  Línea del Poder Judicial de la Federación.  REQUERIMIENTO CORREO ELECTRÓNICO Y  NÚMERO TELEFÓNICO  Tomando en consideración la adopción de las medidas  necesarias para preservar la salud e integridad de las  personas justiciables y del personal de los órganos  jurisdiccionales implementadas en el Acuerdo General  21/2020, del Pleno del Consejo de la Judicatura Federal,  relativo al Esquema de Trabajo y Medidas de Contingencia  en los Órganos Jurisdiccionales por el Fenómeno de Salud  Pública derivado del Virus Covid19, requiérase a las partes a  fin de que se sirvan proporcionar un correo electrónico y  número telefónico móvil donde se puedan localizar, a fin de  que, de ser necesario, se establezca el contacto respectivo,  ello de conformidad con los artículos 5, fracción I y 22,  fracción II, del acuerdo en comento.  EXHORTO A LAS PARTES PARA QUE TRAMITEN  \"JUICIO EN LÍNEA\"  Asimismo, de conformidad con el artículo 22, fracción I  y 28, párrafo segundo, del Acuerdo General 21/2020, del  Pleno del Consejo de la Judicatura Federal, relativo al  Esquema de Trabajo y Medidas de Contingencia en los  Órganos Jurisdiccionales por el Fenómeno de Salud Pública  derivado del Virus Covid19, se exhorta a las partes a que, de  ser posible y tomando en consideración las potenciales  dificultades para acceder a las herramientas tecnológicas  necesarias para ello, continúen la tramitación del caso  mediante el esquema de \"juicio en línea\".  Notifíquese, por lista de acuerdos a las partes al ser  un hecho notorio la reanudación de labores, aunado a  que no suspendieron los asuntos por más de seis meses  y ordenar personalmente las notificaciones iría en  detrimento de las medidas de contención de la pandemia  y protección personal.",
                "expedient_id": 1,
                "created_at": "2020-11-03T18:34:25.090-06:00",
                "updated_at": "2020-11-03T18:34:25.090-06:00"
            },
            {
                "id": 10,
                "date": "03 de Agosto del 2020",
                "description": "...téngasele interponiendo recurso de revisión en contra del proveído de  diez de marzo del año en curso, dictada en el incidente de suspensión relativo al juicio de amparo 193/2020-III.   Con fundamento en los artículos 80, 81 fracción I, inciso a), 84, 86, 88 y 90 de la Ley de Amparo, en relación con el 37, fracción IV, de la Ley Orgánica del Poder Judicial de la Federación, se tiene por interpuesto el recurso de revisión.   Por consiguiente, distribúyanse entre las partes las copias del escrito de agravios exhibidas...",
                "expedient_id": 1,
                "created_at": "2020-11-03T18:34:25.091-06:00",
                "updated_at": "2020-11-03T18:34:25.091-06:00"
            }
        ]
    }
}
```
