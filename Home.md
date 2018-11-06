# Renta per Cápita y Salarios Mínimo y Medio: factores de Calidad de Vida del País
Dataset construido a partir de información publicada en [https://datosmacro.expansion.com](https://datosmacro.expansion.com)

## Contexto: 
Web Scraping - Práctica #1, 
Asignatura Tipología y Ciclo de Vida de los Datos, correspondiente al Máster de Ciencia de Datos, de la Unisersitat Oberta de Catalunya.

## Autor: 
Antonio Carcia

## Notas varias:
La utilidad desarrollada tiene por finalidad la confección de una estructura de tipo dataframe, en la que se recopila información económica a partir del site http://datosmacro.expansion.com, relacionados a la exploración de la calidad de vida de los países que reportan oficialmente su información, a fin de generar un dataset que incluye los datos de interés en formato csv.

Los datos considerados incluyen **Salario Mínimo Interprofesional**, **Salario Medio**, y **Renta per Cápita**. Sin duda pueden incluirse otros indicadores que pueden enriquecer el dataset, y el diseño de la utilidad facilita tal posibilidad, ya que tan solo se requiere incorporar el módulo que se considere oportuno incluir, e invocarlo en la secuencia de instrucciones expuesta en el módulo main.py.

En general, el desarrollo de un nuevo objeto, destinado a la captura de indicadores adcionales a incoporar en el data set, debe seguir las pautas establecidas por los ya suministrados, y apoyarse en los objetos Download() y Throttle(), suministrado en la implementación. Éstos últimos encapsulan el manejo de políticas de acceso al site anfitrión y garantizan la adherencia del proceso de scraping a los términos y condiciones establecidos por el propietario del mismo.

Los objetos definidos para própisotos de la entrega solo se disponen en código fuente, y no están compilados como módulos; así su ejecución requiere de que sean cargados en el ambiente de ejecución en el orden siguiente, antes de ejecutar el modulo main.py: xDownload.py, xThrottle01.py, y luego todos los demás.

El resultado final de la ejección del módulo main, es un archivo separado por comas (myData.csv), en el directorio especifcado: ./dm/csv.

Información en relación a la dispoción de archivos en Fuente y Documentación en general, por favor consultar README.txt