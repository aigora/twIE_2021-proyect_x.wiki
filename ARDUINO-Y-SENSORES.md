
Un sensor de temperatura TPM36 es simplemente un chip que nos devuelve un valor de tensión proporcional a la temperatura a la que está sometido.

El DHT11 y el DHT22 (o AM2302) son dos modelos de una misma familia de sensores, que permiten realizar la medición simultánea de temperatura y humedad.

Estos sensores disponen de un procesador interno que realiza el proceso de medición, proporcionando la medición mediante una señal digital, por lo que resulta muy sencillo obtener la medición desde un microprocesador como Arduino.

Ambos sensores presentan un encapsulado de plástico similar. Podemos distinguir ambos modelos por el color del mismo. El DHT11 presenta una carcasa azul, mientras que en el caso del sensor DHT22 el exterior es blanco.

De ambos modelos, el DHT11 es el hermano pequeño de la familia, y cuenta peores características técnicas. 

Las características del DHT11 son:

Medición de temperatura entre 0 a 50, con una precisión de 2ºC
Medición de humedad entre 20 a 80%, con precisión del 5%.
Frecuencia de muestreo de 1 muestras por segundo (1 Hz)


Con el uso de estos dos sensores, una placa de Arduino y un programa en c, vamos a ser capaces de tomar datos o valores de estos sensores, ya sea ambos a la vez o individualmente, para que nos muestre los máximos, mínimos y un promedio de estas mediciones, así como comprobar si los sensores están operando correctamente.

Ejemplo de operación:
![](https://github.com/aigora/twIE_2021-proyect_x/blob/master/ejemplo%20medicion.png)

