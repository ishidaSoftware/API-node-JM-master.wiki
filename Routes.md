En esta sección de la documentación, exploraremos las rutas de nuestra API desarrollada en Node.js con Express. Las rutas desempeñan un papel fundamental en nuestra aplicación, ya que son las encargadas de dirigir las solicitudes entrantes a las funciones de controlador correspondientes. Esto es crucial para permitir a los usuarios interactuar con nuestra API de manera efectiva y acceder a la información deseada.

El archivo `router.js` que se presenta a continuación contiene una serie de rutas diseñadas para abordar diferentes aspectos de nuestra API, centrándose en tres años específicos: 2023, 2021 y 2019. Cada conjunto de rutas proporciona acceso a información relevante dentro de la API para esos años particulares.


## JM2023
- `/ventas/2023/year/:year`
- `/ventas/2023/coditem/:coditem`
- `/ventas/2023/costo/:costo`
- `/ventas/2023/precio/:precio`
- `/contabilidad/2023/year/:year`
- `/items/2023`
- `/items/2023/year/:year`
- `/compras/2023/year/:year`

## JM2021
- `/ventas/2021/year/:year`
- `/ventas/2021/coditem/:coditem`
- `/ventas/2021/costo/:costo`
- `/ventas/2021/precio/:precio`
- `/contabilidad/2021/year/:year`
- `/items/2021`
- `/items/2021/year/:year`
- `/compras/2021/year/:year`

## JM2019
- `/ventas/2019/year/:year`
- `/ventas/2019/coditem/:coditem`
- `/ventas/2019/costo/:costo`
- `/ventas/2019/precio/:precio`
- `/contabilidad/2019/year/:year`
- `/items/2019`
- `/items/2019/year/:year`
- `/compras/2019/year/:year`

## Ejemplo

Sabiendo que se construye la url de la siguiente manera `ip:puerto/ruta`

Para consumir la primera ruta de la base de datos JM2023 seria de la siguiente manera donde :year viene siendo el parametro año en este caso 2023

```
192.168.1.18:4550/ventas/2023/year/2023
```



