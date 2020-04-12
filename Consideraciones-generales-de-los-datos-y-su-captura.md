

# 1 CONTEXTO

## **1.1 Motivación y entorno**

***“Cada cicatriz que tienes no es un recuerdo de que te hirieron, sino de que sobreviviste”.\***

 

***Michelle Obama\***

 

***Al plantearnos este trabajo y su motivación o aportación de valor, ha sido difícil abstraerse del entorno social que afecta al planeta. Es por esto que teníamos que encontrar alguna aportación o vincular el trabajo con el entorno actual.\***

 

***Por ello y tras analizar el entorno de la pandemia del COVID 19 nos encontramos con este tipo de noticias:\***

 

***- La Vanguardia 24_3_2020:\***  https://byzness.elperiodico.com/es/el-ultimo-dato/20200227/coronavirus-precio-mascarillas-aumenta-700-7866771

***- El Periódico 20_2_2020:\*** https://byzness.elperiodico.com/es/el-ultimo-dato/20200227/coronavirus-precio-mascarillas-aumenta-700-7866771

 

***Nos hemos propuesto trazar el precio de elementos similares de protección personal, como mascarillas de características similares y su precio en los sitios web de los puntos de venta de Amazon en cada país. Es de conocimiento público que Amazon oferta millones de productos a través de la web en donde se detalla información de cada uno de estos, incluido el precio como campo relevante para nuestra investigación.\***

 

***Por otro lado, se utilizará el sitio web Worldometer para la extracción de las estadísticas sobre las víctimas del COVID 19 ya que se trata de un facilitador global de datos sobre la pandemia para entidades gubernamentales, universidades, e instituciones alrededor del mundo. La fuente de datos que maneja Worldometer son los sitios web oficiales de los ministerios de salud o agencias del gobierno de cada país con lo cual se garantiza datos avalados por cada nación.\***

##  

 

# **2 TÍTULO DE LOS DATASETS**

 

***Preparamos dos data sets:\***

 

***- El primer dataset contiene datos de los elementos de mascarillas en cada país en su página de Amazon, el cual incluye descripción del producto, país y precio local.\***

 

***Título: Datos de equipos de protección facial (mascarillas) ofertados en Amazon\***

 

 

***- El segundo dataset contiene los datos oficiales por país de los afectados por la pandemia: infectados, muertos, críticos. etc.\***

 

***Título: Evolución de las víctimas a nivel mundial de la pandemia COVID 19\***

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

# **3 DESCRIPCIÓN DE LOS DATASETS**

 

 

***· Captura de los datos unificados de las víctimas en múltiples países.\***

***Se ha hecho seguimiento del número de casos, número de muertes, número de personas recuperadas, personas en estado crítico y víctimas de la pandemia en una serie de países asociados.\***

 

***Obtendremos los valores desde el «webscrapping» de:\***

**https://www.worldometers.info/coronavirus/**

 

***Comentar que esta web es especialmente dinámica y ha cambiado el formato y estructuración de los datos varias veces desde que comenzamos el proyecto.\***

![img](file:////var/tmp/tmruyevh/0000003b.tmp/img00001.PNG)

 

 

***· Datos de precios de venta de múltiples productos de protección facial en Amazon:\***

 

***También vamos a hacer seguimiento del precio de mascarillas en los países asociados a las webs de venta online de AMAZON.\***

 

***Por lo cual se han capturado las ofertas «frontales de primera página» de mascarillas en las webs de AMAZON de UK, USA, ES, AU, NL, DE. Se hace foco en las mascarillas tipo FFP2 y N95.\***

 

***Tras valorar la forma de controlar el precio de mascarillas hemos tenido múltiples problemas.\***

***1. Falta de marcas identificables.\*** 

***2. Hay miles de formas, marcas blancas (sin marca) y tipos de filtrado.\***

***3. Poca uniformidad entre países.\***

***4. Hemos decidido tomar el fabricante 3M como líder mundial como referencia.\***

***5. Hemos tomados los estándares de calidad FFP2 y N95\***

***6. En algún país no se ha encontrado nada equivalente disponible por lo que realizaremos un conjunto de medidas de varios productos.\***

 

***![img](file:////var/tmp/tmruyevh/0000003b.tmp/img00002.PNG)\***

 

 

***Las webs (con búsqueda incluida) implicadas son:\***

 

**urlSpain =** 

 '[https://www.amazon.es/s?k=MASCARILLAS+FFP2&__mk_es_ES=%C3%85M%C3%85%C5%BD%C3%95%C3%91&ref=nb_sb_noss](https://www.amazon.es/s?k=MASCARILLAS+FFP2&__mk_es_ES=#aM_________ref_nb_sb_noss)'

 


**urlUSA =** '

 https://www.amazon.com/s?k=FFP2+mask&ref=nb_sb_noss_2'



**urlFrance =** 

 '[https://www.amazon.fr/s?k=masque+facial+FFP2&__mk_fr_FR=%C3%85M%C3%85%C5%BD%C3%95%C3%91&ref=nb_sb_noss_2](https://www.amazon.fr/s?k=masque+facial+FFP2&__mk_fr_FR=#aM_________ref_nb_sb_noss_2)'



**urlUK =** 

'https://www.amazon.co.uk/s?k=FFP2+mask&ref=nb_sb_noss_2'

 

**urlGermany =** '[https://www.amazon.de/s?k=Gesichtsmaske+FFP2&__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&ref=nb_sb_noss_2](https://www.amazon.de/s?k=Gesichtsmaske+FFP2&__mk_de_DE=#aM_________ref_nb_sb_noss_2)'



**urlItaly =** 

 '[https://www.amazon.it/s?k=maschera+FFP2&__mk_it_IT=%C3%85M%C3%85%C5%BD%C3%95%C3%91&ref=nb_sb_noss_2](https://www.amazon.it/s?k=maschera+FFP2&__mk_it_IT=#aM_________ref_nb_sb_noss_2)'

 

**urlNetherlands =** 

'[https://www.amazon.nl/s?k=gezichtsmasker+ffp2&__mk_nl_NL=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=296W8O9PQ26GE&sprefix=gezichtsmasker+%2Caps%2C320&ref=nb_sb_ss_i_4_15](https://www.amazon.nl/s?k=gezichtsmasker+ffp2&__mk_nl_NL=#aM_________crid_296W8O9PQ26GE_sprefix_gezichtsmasker_)'



**urlAustralia =** 

'https://www.amazon.com.au/s?k=FFP2+mask&ref=nb_sb_noss_2'

 

***Adicionalmente, se ha realizado la captura de:\***

 

***· Datos de Free proxies activos para navegación a través de ellos.\***

 

***Sabemos que AMAZON tiene una estricta problemática y controles «anti-Scrapping» por ello las capturas de los datos de las paginas previstas, se harán contando con unos proxies de cada país. El código a generar buscará la lista de proxies libres activos en cada país y los rotará para evitar problemas de bloqueo de IP. Esto sería extrapolable a cualquier otra campaña mucho más agresiva de captación de precios.\***

 

***Ha sido imposible recabar su autorización.\***

***Se han capturado los datos de la web:\***

 

**[https://www.us-proxy.org/](https://www.worldometers.info/coronavirus/)**

 

***No se generará un dataset para este fin, sin embargo, se usarán en la captura de datos posterior.\***

 

***![img](file:////var/tmp/tmruyevh/0000003b.tmp/img00003.PNG)\***



# **4 REPRESENTACIÓN GRÁFICA**

 

***Dataset 1: Evolución de las víctimas a nivel mundial de la pandemia COVID 19\***

![img](file:////var/tmp/tmruyevh/0000003b.tmp/img00004.PNG)

 

***Dataset 2: Datos de equipos de protección facial (mascarillas) ofertados en Amazon\***

 

![img](file:////var/tmp/tmruyevh/0000003b.tmp/img00005.PNG)

 

 

 

# **5 CONTENIDO**

## **5.1 DESCRIPCIÓN DEL DATASET 1: evolución de victimas a nivel mundial de la pandemia covid 19.**

***Se ha generado un dataset con resumen de la evolución de los datos capturados de víctimas de la pandemia COVID 19.\***

 

***· Nombre:\*** 

***afectados_pandemia_pais_covid_19.csv\***

 

***· Código DOI:\***    

***Código de DOI publicado en ZENODO.\***

***10.5281/zenodo.3747902\***

 

***· Contenidos:\***

***Datos de parámetros de evolución de los afectados por la pandemia COVID 19 por país.\***

 

***·  Periodo de tiempo:\*** 

***Desde  29/03/2020     a      9/4/2020\***

***· Hora de Extracción:\*** 

***Las extracciones se han realizado a las 11:00 y 21:30, ambas son horas UTC.\*** 

 

***· Detalle de campos:\***   

 

'fecha'                          tipo STRING                 "Fecha de la captura del datos

'pais',                            tipo STRING                 "País al que hacen referencia los datos, salvo un crucero"

'total_casos'                tipo INT                         "Número total de casos que se han contabilizado en el país"

'nuevos_casos'            tipo INT                        "Número total de casos incrementados desde la info anterior en el país"

'muertes_totales'           tipo INT                     "Número total de fallidos en el país "

'nuevas_muertes'          tipo INT                      "Número total de fallecidos incrementados desde la info anterior en el país"

'total_recuperados'      tipo INT                      "Número total de recuperados en el país "

'casos_activos'               tipo INT                      "Número total de casos en tratamiento en el país "

'criticos'                          tipo INT                      "Número total en tratamiento en UCI en el país "

'casos_por_millon'        tipo INT                      "Ratio de casos por millón de habitantes en el país "

'muertes_por_millon'   tipo INT                      "Ratio de muertes por millón de habitantes en el país "

 

***· Comentarios:\***   

***Es posible que existan días sin contenidos por falta de capturas debido al cambio constante en la estructura de la página.\***



## **5.2 DESCRIPCIÓN DEL DATASET 2: datos de equipos de protección FACIAL (MASCARILLAS) ofertados en amazon**

 

***Se ha generado una tabla con la captura de productos de protección facial por día y por país con precios unitarios.\***

 

***· Nombre:\*** 

***Evolucion_precios_EPP\***

 

***(nota: EPP = Elementos de protección personal)\***

***· Código DOI:\***    

***Código de DOI publicado en ZENODO.\***

***10.5281/zenodo.3747888\***

 

***· Contenidos:\***

***Datos de los productos de Amazon de mascarillas con precios por elemento identificados.\***

***·  Periodo de tiempo:\*** 

***Desde  29/03/2020     a      9/4/2020\***

***· Hora de Extracción:\*** 

***Las extracciones se han realizado a las 11:00 y 21:30, ambas son horas UTC.\*** 

***· Detalle de campos:\***  

'asin'                               tipo STRING                 "Código de identifícación único de product de AMAZON"

'description'                  tipo STRING                  'Texto descriptivo del producto'

'dateTime'                     tipo TIMESTAMP           'Cadena de carateres que contiene fecha y hora GMT'

'date'                              tipo DATETIME              ' Formato diferente de la misma fecha / hora de captura   '

'country'                        tipo STRING                   'Pais al que pertenece a distribución del producto    '

Valores posibles: 'Spain', 'USA', 'France', 'UK', 'Germany', 

'Italy', 'Netherlands', 'Australia'



'currency'                      tipo STRING                   ' Moneda aplicable al precio inferior  '

Valores posibles: ''Euro', 'Dólar', 'Libra Esterlina'



'price'                             tipo FLOAT.64              ' Precio de venta del producto en moneda local (de paquete, 

​                                          puede no ser un precio unitario)' 



## **5.3 RELACIÓN ENTRE AMBOS DATASETS.**

 

***Ambos dataset se refieren a hechos diferentes por lo que sólo tienen en común la ubicación geográfica.\***

 

***En este caso los campos relacionales en cada dataset son:\***

 

***-  DATASET 1:   'pais'\***

***-  DATASET 2:  'country'\***

 

***Estos campos al momento se encuentran normalizados por lo que pueden ser utilizados para relacionar ambas bases de datos.\***

 

***En un desarrollo futuro se relacionarán en un dataset único mediante un campo calculado "country_id"\*** 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

 

# **6 AGRADECIMIENTOS**

 

***· AMAZON\***

 

***Pese a que AMAZON en sus documentos de robots.txt prohíbe expresamente el «Webscraping», hemos solicitado la autorización vía correo electrónico sin respuesta al día de hoy, pero suponemos que no tendrá inconveniente en una investigación de carácter meramente divulgativo y sin uso comercial.\***

 

***· WORLDOMETERS\***

 

 

***Agradecemos a Worldometer a través de sitio web\*** [https://www.worldometers.info/coronavirus/ ](https://www.worldometers.info/coronavirus/)***por el trabajo diario de agregación de datos que efectúan a fin de facilitar información oficial sobre los afectados por la pandemia en cada país.\***

 

 

***· US-PROXY\***

 

***Agradecemos a\* [https://www.us-proxy.org/](https://www.worldometers.info/coronavirus/)**[ ](http://spys.one/en/)***el trabajo de monitorización constante de «free proxies» de internet precisamente orientada a usos como el de este informe.\***

 



##  

# **7 INSPIRACIÓN**

 

***· Futuro uso de los datos e Hipótesis de investigación futuras.\***

 

***Vamos a intentar observar si de promedio, un conjunto de ofertas de mascarillas de protección facial sube de precio en base a:\***

 

***- El paso del tiempo.\***

***- La evolución de los casos por país y sus variables asociadas: Infectados y datos asociados.\***

 

***Para ello dejamos las bases puestas para analizar si hay alguna correlación entre el incremento de casos diario por país (o mediciones accesorias) y la variación de precios.\***

 

***No tenemos claro que los titulares de prensa serán tan reales en el suministro «on-line» que es el único que queda activo en este momento.\***

 

# **8** **LICENCIA**

 

***· LICENCIA DE USO DE LOS DATASETS.\***

 

***Usted es libre de:\***

 

***Compartir               —        copiar y redistribuir el material en cualquier medio o formato\***

***Adaptar               —        remezclar, transformar y crear a partir del material\***

 

***El licenciador no puede revocar estas libertades mientras cumpla con los términos de la licencia.\***

 

***RECONOCIMIENTO -NOCOMERCIAL-COMPARTIR-IGUAL4.0 INTERNACIONAL\***

***CC BY-NC-SA 3.0\***

![img](file:////var/tmp/tmruyevh/0000003b.tmp/img00006.PNG)

 

 