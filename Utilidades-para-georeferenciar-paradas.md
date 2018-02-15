Describimos algunas herramientas que nos pueden ayudar a la hora de obtener las coordenadas de una parada, conversión de coordenadas y obtención de direcciones postales.

### ToC
1. [Conceptos](#conceptos)
1. [Obtener coordenadas de Google Maps](#obtener-coordenadas-de-google-maps)
1. [Visualizar en mapa un punto y convertir coordenadas](#visualizar-en-mapa-un-punto-y-convertir-coordenadas)

> ... EN CONSTRUCCIÓN ...


***


# Conceptos
* **Sistemas de coordenadas**: El sistema de coordenadas de geolocalización que utilizamos en Viajabus es ` ETRS89 USO30 ` frente al ` WGS84 ` que utiliza Google. Se describen:

   | Entorno | Name | Area | Exactitud | Código EPSG
   | --- | --- | --- | --- | ---
   | Utilizado en Viajabus | ` ETRS89 / UTM zone 30N (N-E) ` | Europe between 6°W and 0°W: Faroe Islands offshore; Ireland - offshore; Jan Mayen - offshore; Norway including Svalbard - offshore; Spain - onshore and offshore. | 1 m | 25830 |
   | Utilizado en Google Maps | ` WGS 84 ` | World. | ? m | 4326 |

[⇡ Ir a ToC](#toc)


# Obtener coordenadas de Google Maps
Buscar en [Google Maps](https://www.google.es/maps) es bastante eficiente ya que se pueden indicar diferentes conceptos como elemento de búsqueda y con una semántica muy flexible: direcciones postales, nombre de zonas, monumentos, servicios, etc. Luego es fácil ir afinando hasta encontrar el sitio adecuado. Además existen muchos puntos ya referidos y se puede combinar con la imagen de satélite.

Ilustramos un ejemplo para obtener las coordenadas de la estación de autobuses Plaza de Armas de Sevilla.

> En relación a las coordenadas obtenidas, observa que la primera componente es la **latitud** (_componente y_) y la segunda es la **longitud** (_componente x_).

## Pasos: ##
1. Accede a [Google Maps](https://www.google.es/maps) y en el cuadro de búsqueda detalla la ubicación a encontrar, en este ejemplo "estación de autobuses Plaza de Armas de Sevilla":

   Acertamos a la primera:

   ![Obtener coordenadas en Google Maps, paso 1-1](images/Paradas/ugp-google-maps-01.png)

   Si cierras el cuadro de búsqueda puedes ver que ya existe en Google un punto que representa a la estación de autobuses:

   ![Obtener coordenadas en Google Maps, paso 1-2](images/Paradas/ugp-google-maps-02.png)

2. Haz clic con el botón secundario (el botón derecho) en el punto del que deseas obtener las coordenadas (en este ejemplo sobre el icono del autobús antes remarcado). Se muestra un menú emergente de opciones, selecciona ` ¿Qué hay aquí? `.

   ![Obtener coordenadas en Google Maps, paso 2-1](images/Paradas/ugp-google-maps-03.png)

   En la parte inferior del mapa puedes ver el detalle del punto y las coordenadas según el sistema empleado por Google:

   ![Obtener coordenadas en Google Maps, paso 2-2](images/Paradas/ugp-google-maps-04.png)

3. Ya tienes las coordenadas. Si haces clic en ellas,  se abre el cuadro de búsqueda cumplimentado con dichas coordenadas. Esto te permite obtenerlas tanto en notación decimal como en notación de grados, minutos y segundos:

   ![Obtener coordenadas en Google Maps, paso 3-1](images/Paradas/ugp-google-maps-05.png)

[⇡ Ir a ToC](#toc)

# Visualizar en mapa un punto y convertir coordenadas
En la página http://epsg.io/ hay herramientas para visualizar un punto en un mapa, utilizar diferentes mapas ([Google Maps](https://www.google.es/maps), [Open Street Map](https://www.openstreetmap.org), ...). También puedes utilizar diferentes sistemas de coordenadas y trasladar coordenadas de un sistema a otro.

![Web epsg.io](images/Paradas/ugp-epsg-01.png)

Relacionamos varios ejemplos de uso a partir del ejemplo de la estación de autobuses Plaza de Armas de Sevilla.

## Visualizar un lugar en los diferentes mapas disponibles ##
1. Desde la página inicial de [epsg.io](http://epsg.io/) pulsa en ` Get position on a map `:

   ![Botón Get position on a map](images/Paradas/ugp-epsg-02.png)

1. Se muestra un mapa a nivel global:

   ![Interfaz general del mapa](images/Paradas/ugp-epsg-03.png)

   1. Con los botones `+ ` y ` - ` (área resaltada ` 1 `) o la rueda del ratón,  varias el nivel de acercamiento y arrastrando sobre el mapa sitúas la cruceta sobre el punto deseado.
   1. En el desplegable ` 2 ` podes seleccionar el mapa a utilizar de los disponibles en la lista.
   1. En el área ` 3 ` ves las coordenadas sobre las que se encuentra la cruceta. En la zona inferior del mapa se reseña el sistema de coordenadas en uso; en el ejemplo el sistema que utiliza Google.
   1. En el área ` 4 ` se supone que puedes introducir una dirección, aunque actualmente no parece funcionar.

1. Tras cambiar el mapa, ampliar y deslizar la imagen, llegas al punto de interés y obtienes las coordenadas:

   ![Estación autobuses](images/Paradas/ugp-epsg-04.png)

## Cambiar el sistema de coordenadas ##
1. Una vez situado en un punto, pulsa el botón ` Change ` para cambiar el sistema de coordenadas:

   ![Estación autobuses - botón Change](images/Paradas/ugp-epsg-05.png)

1. Se muestra un cuadro de selección:

   ![Selección coordinate system](images/Paradas/ugp-epsg-06.png)

1. Selecciona las coordenadas que usa Viajabus:
   1. El sistema de coordenadas empleado en Viajabus es ` ETRS89 / UTM30 ` y tiene el código ` EPSG 25830 `. Introduce el valor ` 25830 ` y pulsa ` Search `
   1. Se muestra en la tabla el sistema de coordenadas que buscas (puedes utilizar otros criterios de búsqueda y se mostrarían la(s) fila(s) resultantes). Haz clic en la fila para resaltarla y pulsa en ` Select `

      ![Selección sistema coordenadas Viajabus](images/Paradas/ugp-epsg-07.png)

   1. Regresas al mapa utilizando el nuevo sistema de coordenadas y con los valores ajustados:

      ![Estación autobuses UTM30](images/Paradas/ugp-epsg-08.png)

## Transformar directamente coordenadas de un sistema a otro ##
1. Pulsando en ` Transform ` en la pantalla de mapa o en ` Transform coordinates ` desde la pantalla inicial llegas a una pantalla para transformar coordenadas entre sistemas de referencia:

   ![Transform coordinates](images/Paradas/ugp-epsg-09.png)

   1. En la zona de la izquierda tienes el sistema y los valores de entrada y en la zona de la derecha los de salida.
   1. Pulsando en el botón ` Change ` izquierdo seleccionas el sistema de coordenadas desde el que vas a transformar. Pulsando en el ` Change ` derecho seleccionas el sistema de coordenadas destino de la transformación. Como ejemplo transforma coordenadas del sistema Google al de Viajabus: selecciona ` EPSG 4326 ` como sistema de entrada y ` EPSG 25830 ` como salida:

      ![Transform coordinates to EPSG 25830](images/Paradas/ugp-epsg-10.png)

   1. Introduce las coordenadas en los campos de la izquierda. En función del sistema de coordenadas se muestran como ` X ` e ` Y ` o como ` Longitud ` y ` Latitud `. En este último caso también puedes seleccionar el formato de entrada: ` grados - minutos - segundos ` o `grados - minutos ` o ` valores decimales `. Para el ejemplo pulsa 2 veces en ` Format: D°M'S" ` para cambiarlo a ` Format: Decimal ` e introduce ` -6.003991 ` en longitud y ` 37.391875 ` en latitud:

      ![Entrando coordenadas](images/Paradas/ugp-epsg-11.png)

   1. Pulsa ` Transform ` y obtienes la conversión resultante:

      ![Coordenadas transformadas](images/Paradas/ugp-epsg-12.png)

   1. Otros puntos de interés:

      1. Pulsando en ` Swap ` intercambias el sistema de coordenadas y los valores entre la zona de entrada y de salida.
      1. Pulsando en ` Show position on a map ` se visualiza el mapa centrado en las coordenadas indicadas:

         ![Mapa coordenadas transformadas](images/Paradas/ugp-epsg-13.png)

      1. Pulsando en ` More details ` obtienes información detallada en relación al sistema de coordenadas seleccionado.


[⇡ Ir a ToC](#toc)
