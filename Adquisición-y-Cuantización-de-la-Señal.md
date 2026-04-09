# Proceso de Digitalización 

La información adquirida mediante el uso de equipos biomédicos sevtransmite de manera digital. Para ello, existe un procedimiento de
conversión desde el fenómeno real que se desea adquirir hasta elvalmacenamiento de los datos en un computador.

El proceso de digitalización se realiza a través de las siguientes etapas:

1. Transducción de la señal
2. Acondicionamiento analógico
3. Conversión analógico-digital

## Transducción de la señal

Es la conversión de un tipo de energía a otro tipo de energía.

La codificación en una computadora solo puede realizarse actravés de energía eléctrica; por tanto, las señales deben
convertirse en voltaje analógico.

Los transductores son específicos para cada tipo señal.

Ejemplos:

* Electrodos ECG → actividad cardíaca → señal eléctrica
* Electrodos EEG → actividad cerebral → señal eléctrica
* Sensor de presión → presión arterial → voltaje
* Termistor → temperatura corporal → resistencia/voltaje

## Acondicionamiento analógico
Es el proceso de acondicionamiento de la señal.

Este proceso está relacionado con la amplificación y filtrado de la señal analógica adquirida por un transductor.

El propósito general de esta etapa es dar el mejor escenario entre señales con baja amplitud y ancho de banda limitado
con el conversor analógico-digital (ADC)

## Conversión analógico-digital

Es un dispositivo que transforma una señal en tiempo continúo adquirida con un transductor a una señal digital que pueda ser representada en una computadora.

Este proceso involucra dos estapas importantes: el muestreo y la cuantización.

El muestreo es la cantidad de muestras que se toman por segundos.

Está asociado estrictamente a la frecuencia de muestreo.

La cuantización es el proceso en donde la amplitud de la señal continua es convertida a señal digital. Este valor está limitado a un
número finito de un conjunto de valores.

### Muestreo

La cantidad de muestras que se deben adquirir por segundo es determinada por la frecuencia de muestreo (𝐹𝑠). Este valor debe ser lo suficientemente grande para adquirir todas las frecuencias de la señal, es por ello que debe de cumplir el criterio de Nyquist el cual establece lo siguiente:

𝐹𝑠 ≥ 2𝐹𝑚𝑎𝑥

Donde 𝐹𝑚𝑎𝑥 es la frecuencia con mayor velocidad de la señal.

El no satisfacer esta condición generará aliasing.

En la práctica, se puede evitar el aliasing utilizando un filtro pasabajos antes del proceso de muestreo.

Este filtro es particularmente útil y debe utilizarse debido a que su función, además de ser anti-aliasing, es la de eliminar el ruido de la señal que se genere en las altas frecuencias y que posteriormente pasaría a bajas frecuencias.

### Cuantización

Si se desea realizar la conversión de alguna muestra, se debe normalizar el valor a cuantizar. Por ejemplo, si la señal analógica generada es de 7.1 V la ecuación a realizar es la siguiente:

7.1 / 0.625 V = 11.36

Dado que no es posible tener valores decimales en los niveles de cuantización, se aplica un redondeo simple. Por lo que el valor de 7.1 V corresponde al nivel de cuantización 11. Por tanto, el valor analógico leído como 7.1 V, sería almacenado como el voltaje 6.875 V.

Esto inevitablemente genera lo que se conoce como **error de cuantización**.


### Error de cuantización

Rango: El error de cuantización se ubica entre −∆/2 y ∆/2 donde ∆ es el tamaño del paso de cuantización. Esto debido a que el valor cuantizado es el centro de un intervalo de cuantización y el valor real recae en cualquier lugar del intervalo.

Ruido de cuantización: El error de cuantización se considera a menudo como una forma de ruido de cuantización.