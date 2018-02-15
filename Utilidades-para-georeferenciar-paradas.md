Describimos algunas herramientas que nos pueden ayudar a la hora de obtener las coordenadas de una parada, conversión de coordenadas y obtención de direcciones postales.

### ToC
1. [Conceptos](#conceptos)
1. [Obtener coordenadas de Google Maps](#obtener-coordenadas-de-google-maps)
> ... EN CONSTRUCCIÓN ...


***


# Conceptos
* **Sistemas de coordenadas**: El sistema de coordenadas de geolocalización utilizamos es ETRS89 USO30. Se describe:

   | Entorno | Name | Area | Exactitud | Código EPSG
   | --- | --- | --- | --- | ---
   | Utilizado en JdA | ` ETRS89 / UTM zone 30N (N-E) ` | Europe between 6°W and 0°W: Faroe Islands offshore; Ireland - offshore; Jan Mayen - offshore; Norway including Svalbard - offshore; Spain - onshore and offshore. | 1 m | 25830 |
   | Utilizado en Google Maps | ` WGS 84 ` | World. | ? m | 4326 |

[⇡ Ir a ToC](#toc)


# Obtener coordenadas de Google Maps
Sabemos que buscar en [Google Maps](https://www.google.es/maps) es bastante eficiente ya que se pueden indicar direcciones postales, nombre de zonas, monumentos, servicios, etc y luego ir afinando hasta encontrar el sitio adecuado. Además existen muchos puntos ya referidos y se puede combinar con facilidad con la imagen de satélite.

Ilustramos un ejemplo para obtener las coordenadas de la estación de autobuses Plaza de Armas de Sevilla.

> En relación a las coordenadas obtenidas, reseñar que la primera componente es la **latitud** y la segunda es la **longitud**.

## Pasos: ##
1. Accede a [Google Maps](https://www.google.es/maps) y en el cuadro de búsqueda detalla la ubicación a encontrar, en este ejemplo "estación de autobuses Plaza de Armas de Sevilla":

   En este caso acertamos a la primera:

   ![Obtener coordenadas en Google Maps, paso 1-1](images/Paradas/ugp-google-maps-01.png)

   Al cerrar el cuadro de búsqueda podemos ver que ya existe en Google un punto que representa a la estación de autobuses:

   ![Obtener coordenadas en Google Maps, paso 1-2](images/Paradas/ugp-google-maps-02.png)

2. Clic con el botón secundario (el botón derecho) en el punto del que deseamos obtener las coordenadas, en este ejemplo sobre el icono del autobús antes remarcado. Se muestra un menú emergente de opciones y seleccionamos ` ¿Qué hay aquí? `.

   ![Obtener coordenadas en Google Maps, paso 2-1](images/Paradas/ugp-google-maps-03.png)

   En la parte inferior del mapa se muestra el detalle del punto y las coordenadas según el sistema empleado por Goolge:

   ![Obtener coordenadas en Google Maps, paso 2-2](images/Paradas/ugp-google-maps-04.png)

3. Podemos anotar las coordenadas, o incluso hacer clic en ellas y se abre el cuadro de búsqueda con dichas coordenadas lo que permite obtenerlas tanto en notación decimal como en notación de grados, minutos y segundos:

   ![Obtener coordenadas en Google Maps, paso 3-1](images/Paradas/ugp-google-maps-05.png)


[⇡ Ir a ToC](#toc)
