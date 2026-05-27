# Driveway Object Detection RC

Sistema para una maqueta de driveway con Arduino UNO R4 WiFi, iPhone como camara cenital, porton con servo y dos LEDs RGB para zonas de 15 x 15 cm.

## Componentes

- `arduino/DrivewayController`: firmware para Arduino UNO R4 WiFi.
- `vision`: detector OpenCV que lee la camara del iPhone desde una Mac/laptop.
- `docs/driveway-system.md`: guia de cableado, calibracion y uso.

## Flujo

1. El iPhone apunta hacia abajo y ve la maqueta.
2. La computadora corre `vision/driveway_detector.py`.
3. El detector manda al Arduino si hay carro acercandose u objeto en cada cuadro.
4. El Arduino abre el porton, prende luces progresivas y marca objetos en rojo.
5. Desde el celular se controla el sistema entrando a la IP del Arduino.

## Inicio rapido

Lee primero:

```text
docs/driveway-system.md
```

Luego configura:

- `arduino/DrivewayController/arduino_secrets.h` con tu WiFi.
- `vision/config.json` con la IP del Arduino y el `camera_source` del iPhone (actualmente `1`, detectado como camara valida).
