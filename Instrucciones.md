# Soldadura y cableado de componentes
Otra dimensión importante es el hardware del proyecto, en figura 9 se enseña como un sensor el cual es el MMA8451 (muy similar a MMA8452Q) conectado a la Raspberry Pi Pico. Similar a lo anterior se debe realizar un cableado y soldadura de los pines en la Raspberry Pi Pico. Dentro del cableado se debe conectar el pin de suministro de energía (3,3 V pin 36 de la Raspberry Pi Pico), el pin de tierra (pin 23 en Rb Pi Pico),finalmente los pines de SCL y SDA que realizan el bus I2C permitiendo la escritura y lectura de los datos de los registradores del sensor.
Con la soldadura se realizó entre los pines y la Raspberry Pi Pico, lo mismo ocurre entre los pines y el sensor, lo importante a la hora de realiza la soldadura es que no se dañe ningún componente por excesiva temperatura o que entre los pines no se conecten (lo cual podría provocar un cortocircuito dañando la placa).Cabe mencionar, la conexión USB entre la placa y el computador para él envió de datos entre estos. Figura 10 muestra el proyecto conectado y con los pines soldados para un correcto funcionamiento.
![image](https://user-images.githubusercontent.com/45111497/178079721-c22e1648-54b1-4bf6-994b-43c510b4a6cb.png)
![image](https://user-images.githubusercontent.com/45111497/178079725-5d0e1171-1ab9-4ace-97fe-b1567f2ee0de.png)

# Datasheet MMA8452Q

<p class=MsoNormal style='margin-left:35.4pt'><span lang=ES style='mso-bidi-font-size:
12.0pt;line-height:115%;mso-bidi-font-family:"Times New Roman";mso-ansi-language:
ES'>Parte importante de obtener datos desde el sensor MEMS es conocer sus
características y como trabajar con el código para que el sensor envié la data
que estamos interesados en estudiar. Todas estas funciones que otorga el sensor
MMA8452Q se encuentran en el datasheet de este , a continuación, solo se
resumirá las funcionalidades que se usaron en el código para la extracción de
datos.<o:p></o:p></span></p>

<p class=MsoNormal style='margin-left:35.4pt'><span lang=ES style='mso-bidi-font-size:
12.0pt;line-height:115%;mso-bidi-font-family:"Times New Roman";mso-ansi-language:
ES'>Desde [10], existe una tabla que enseña el mapa de direcciones de los
registradores (toma relevancia esto para utilizar el protocolo de comunicación
I2C), estos registradores van guardando el dato de aceleración y toma una nueva
muestra dependiendo de cuando sea solicitado. En tabla 5 se presenta
registradores que mantienen la data en la que estamos interesados de obtener.<o:p></o:p></span></p>

<p class=MsoCaption align=center style='text-align:center'><a
name="_Toc108196951"><b><span style='font-size:12.0pt;color:windowtext;
font-style:normal'>Tabla </span></b></a><!--[if supportFields]><span
style='mso-bookmark:_Toc108196951'></span><span style='mso-element:field-begin'></span><span
style='mso-bookmark:_Toc108196951'><b><span style='font-size:12.0pt;color:windowtext;
font-style:normal'><span style='mso-spacerun:yes'> </span>SEQ Tabla \* ARABIC <span
style='mso-element:field-separator'></span></span></b></span><![endif]--><span
style='mso-bookmark:_Toc108196951'><b><span style='font-size:12.0pt;color:windowtext;
font-style:normal'><span style='mso-no-proof:yes'>5</span></span></b></span><!--[if supportFields]><span
style='mso-bookmark:_Toc108196951'></span><span style='mso-element:field-end'></span><![endif]--><span
style='mso-bookmark:_Toc108196951'></span><span style='mso-bookmark:_Toc108196951'><b><span
lang=ES style='font-size:12.0pt;mso-bidi-font-size:18.0pt;mso-bidi-font-family:
"Times New Roman";color:windowtext;mso-ansi-language:ES;font-style:normal'>:
Registradores de aceleraciones en X, Y, Z (fuente: [</span></b></span><span
style='mso-bookmark:_Toc108196951'><span lang=ES style='font-size:12.0pt;
mso-bidi-font-size:18.0pt;mso-bidi-font-family:"Times New Roman";color:windowtext;
mso-ansi-language:ES;font-style:normal'>10<b>] )</b></span></span><b><span
lang=ES style='font-size:12.0pt;mso-bidi-font-size:18.0pt;mso-bidi-font-family:
"Times New Roman";color:windowtext;mso-ansi-language:ES;font-style:normal'><o:p></o:p></span></b></p>

<div align=center>



Nombre | Dirección Registrador
-- | --
OUT_X_MSB | 0x01
OUT_X_LSB | 0x02
OUT_Y_MSB | 0x03
OUT_Y_LSB | 0x04
OUT_Z_MSB | 0x05
OUT_Z_LSB | 0x06



</div>

<!--EndFragment-->
</body>

</html>
Parte importante de obtener datos desde el sensor MEMS es conocer sus características y como trabajar con el código para que el sensor envié la data que estamos interesados en estudiar. Todas estas funciones que otorga el sensor MMA8452Q se encuentran en el datasheet de este , a continuación, solo se resumirá las funcionalidades que se usaron en el código para la extracción de datos.
Desde [10], existe una tabla que enseña el mapa de direcciones de los registradores (toma relevancia esto para utilizar el protocolo de comunicación I2C), estos registradores van guardando el dato de aceleración y toma una nueva muestra dependiendo de cuando sea solicitado. En tabla 5 se presenta registradores que mantienen la data en la que estamos interesados de obtener.

# Código Micro Python

Código para utilizar con Thonny IDLE se encuentra en el siguiente link:
https://github.com/irekzo/raspberry-pi-pico-mma8562q/blob/main/Code

# Procesamiento de los datos

Una vez que los datos sean enviados al computador deben ser procesados para obtener forma de onda en el dominio del tiempo y ser capaces de analizar indicadores claves que serán mencionados en análisis de vibraciones. Se piensa utilizar Excel u otro software para analizar y realizar gráficos de forma de onda en el dominio del tiempo.
En la adquisición y experimentación de señales para el análisis de vibraciones mecánicas a través de acelerómetros, es lo ideal analizar no solo su representación en el dominio del tiempo, sino también su respuesta en el dominio de las frecuencias. Lamentablemente, por restricciones de la FFT y la adquisición de datos realizar gráficos en el dominio de las frecuencias se vuelve complejo por falta de una frecuencia más alta de muestreo, aun así, como se mencionó que el presente trabajo iba a tomar un enfoque práctico se intentará realizar y ver los resultados a modo de observar los fundamentos que este requiere.
Una vez obtenidos los datos son guardados en un archivo CSV, posteriormente, se filtran los datos siendo categorizados para la facilitación a la hora de realizar el script en Python a través de Jupyter Notebook para realizar las formas de onda de las vibraciones medidas como la FFT de estos. En anexos A4 son presentados los códigos para la realización de lo anterior.


