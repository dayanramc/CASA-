# DESARROLLO DEL PROYECTO: COCINA Y GARAJE INTELIGENTE CON ESP32 Y VISIÓN ARTIFICIAL

El proyecto desarrollado consistió en la construcción de un sistema integrado de **cocina inteligente y garaje inteligente**, utilizando tecnología IoT, sensores electrónicos, ESP32, programación en Arduino IDE, Python y procesamiento de imágenes.

## Desarrollo de la cocina inteligente

Para la cocina inteligente se utilizó una **ESP32** como controlador principal del sistema. El objetivo fue monitorear variables ambientales, generar alertas y automatizar acciones relacionadas con una cocina doméstica.

Se implementó un **sensor DHT11** para medir la temperatura ambiente. Este sensor se conectó al pin **GPIO4** de la ESP32. Mediante programación en Arduino IDE se realizó la lectura continua de la temperatura usando la librería DHT.

El sistema compara constantemente la temperatura medida con un valor de referencia de **30°C**.

Cuando la temperatura supera este valor, se activa un **LED de temperatura** conectado al **GPIO33**, indicando visualmente un aumento de calor dentro de la cocina.

Adicionalmente, se implementó un **sensor MQ2** encargado de detectar gases, humo o posibles fugas. El pin analógico del MQ2 fue conectado al **GPIO34**.

La ESP32 realiza lecturas constantes mediante:

```cpp
analogRead(MQ2)
```

Cuando el valor leído supera el umbral configurado, el sistema interpreta una posible presencia de gas y activa una alarma sonora.

La alarma fue implementada mediante un **buzzer** conectado al **GPIO25**.

El buzzer se controla usando:

```cpp
tone(BUZZER,1000)
```

permitiendo generar una señal acústica de advertencia.

También se implementó una simulación de estufa inteligente utilizando un **LED conectado al GPIO26**.

Este LED representa el encendido de la estufa y puede controlarse mediante comandos enviados desde el monitor serial.

El usuario puede escribir:

```plaintext
encender
```

para activar la estufa simulada.

Y escribir:

```plaintext
apagar
```

para apagarla.

Todo el sistema fue programado usando estructuras condicionales, lectura serial, manejo de pines digitales y adquisición de datos desde sensores.

La cocina inteligente permite:

• Monitoreo de temperatura.

• Detección de gas.

• Activación automática de alarmas.

• Simulación de encendido y apagado de estufa.

• Visualización de estados mediante LEDs.

---

## Desarrollo del garaje inteligente

El segundo módulo del proyecto correspondió al desarrollo de un **garaje inteligente basado en visión artificial**.

Para esta parte se utilizó un **celular como cámara IP**, transmitiendo video en tiempo real mediante la aplicación **DroidCam**.

La cámara se conectó a Python usando una dirección IP:

```python
url='http://192.168.5.145:4747/video'
```

La conexión de video fue gestionada mediante la librería **OpenCV**.

Inicialmente se importaron las librerías:

```python
import cv2
import numpy as np
```

OpenCV permitió capturar video, procesar imágenes, dibujar elementos gráficos y visualizar resultados.

NumPy se utilizó para crear matrices y rangos de color.

El sistema se diseñó para reconocer vehículos presentes en una maqueta de parqueadero.

Debido a que los vehículos utilizados eran miniaturas y no carros reales, se implementó una estrategia de **detección por color** en lugar de YOLO tradicional.

La imagen capturada se transformó al espacio de color HSV:

```python
hsv=cv2.cvtColor(frame,cv2.COLOR_BGR2HSV)
```

Esto facilita la identificación de colores específicos.

Posteriormente se definió un rango de color morado para detectar el vehículo de la maqueta:

```python
lower=np.array([110,50,50])

upper=np.array([170,255,255])
```

Con estos valores se creó una máscara binaria:

```python
mask=cv2.inRange(hsv,lower,upper)
```

La máscara conserva únicamente las regiones del color seleccionado.

Después se localizaron los contornos presentes en la imagen mediante:

```python
cv2.findContours()
```

Los contornos encontrados fueron filtrados usando el cálculo de área.

Solo se aceptaron objetos con un área superior a 400 píxeles para evitar ruido o falsas detecciones.

Posteriormente se obtuvieron las coordenadas del objeto detectado:

```python
x,y,w,h=cv2.boundingRect(cnt)
```

Esto permitió calcular la posición del vehículo dentro del video.

El sistema se configuró con **6 parqueaderos**, organizados en una distribución de **3 espacios a la izquierda y 3 espacios a la derecha**.

Cada parqueadero fue definido mediante coordenadas:

```python
puestos=[

(0,0,320,170),

(0,160,320,340),

(0,320,320,480),

(300,0,640,170),

(300,160,640,340),

(300,320,640,480)

]
```

Cada conjunto de valores representa:

```plaintext
x1,y1,x2,y2
```

es decir, el área ocupada por cada espacio de parqueo.

El programa verifica continuamente si el centro del carro detectado se encuentra dentro de alguno de los espacios definidos.

Si esto ocurre, el parqueadero cambia su estado a:

```plaintext
OCUPADO
```

En caso contrario, se mantiene como:

```plaintext
LIBRE
```

Los estados son representados gráficamente:

• Verde → Parqueadero libre.

• Rojo → Parqueadero ocupado.

Adicionalmente, se configuró que los espacios **P3 y P5** permanezcan ocupados permanentemente como parte de la lógica implementada.

La visualización del sistema se realiza mediante:

```python
cv2.imshow()
```

permitiendo observar en tiempo real el estado completo del parqueadero.

---

## Automatización del acceso al garaje

Para completar el sistema se utilizó un **servomotor SG90** conectado a una **ESP32**.

Las conexiones realizadas fueron:

Servo naranja → GPIO18

Servo rojo → 5V

Servo marrón → GND

El servomotor representa la puerta automática del garaje.

La programación se realizó usando la librería:

```cpp
ESP32Servo
```

La puerta cambia entre diferentes ángulos de apertura mediante:

```cpp
puerta.write(90)
```

para abrir.

y

```cpp
puerta.write(0)
```

para cerrar.

El sistema permite automatizar el ingreso al parqueadero dependiendo de la disponibilidad de espacios.

---

## Resultado final del proyecto

Como resultado se desarrolló un sistema funcional compuesto por dos módulos inteligentes.

La **cocina inteligente** permite supervisar temperatura, detectar gas, activar alarmas y controlar una estufa simulada.

El **garaje inteligente** permite detectar vehículos mediante visión artificial, identificar espacios libres y ocupados y automatizar la apertura de una puerta usando un servomotor.

La integración de ESP32, sensores, Python, OpenCV y procesamiento de imágenes permitió construir una solución basada en automatización, electrónica y sistemas inteligentes.
