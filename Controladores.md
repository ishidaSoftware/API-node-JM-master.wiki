En esta sección de la documentación, adentraremos en los controladores de nuestra API desarrollada en Node.js con Express. Los controladores son pilares fundamentales de nuestra aplicación, responsables de gestionar las solicitudes entrantes y orquestar las respuestas correspondientes.

Cada controlador asume la responsabilidad de un conjunto específico de funcionalidades y operaciones dentro de la API. En este caso, nuestra API está diseñada exclusivamente para manejar solicitudes de tipo GET, lo que significa que se enfoca en la obtención de información del servidor.

Estos controladores residen en la ubicación src/controllers y se dividen en cuatro objetos principales: 

## Compras

El controlador de Compras se encarga de gestionar las solicitudes relacionadas con los datos de compras de tres años diferentes: 2023, 2021 y 2019. Ofrece las siguientes funciones:

- `getComprasByYear(JM2023)`: Esta función obtiene datos de compras correspondientes al año especificado en la base de datos del año 2023.

- `getComprasByYear2021(JM2021)`: Permite acceder a los datos de compras del año especificado en la base de datos del año 2021.

- `getComprasByYear2019(JM2019)`: Esta función recupera información de compras del año especificado en la base de datos del año 2019.

Dentro de cada uno de los controladores mencionados, utilizamos funciones y métodos específicos para interactuar con la base de datos. A continuación, se muestra un ejemplo de cómo se construye una consulta utilizando estas funciones:

### Ejemplo de Uso en `getComprasByYear2019(JM2019)`

```javascript
import { getConnection2019 } from '../database';
import { queries2019 } from '../database/querys';

export const getComprasByYear2019 = async (req, res) => {
    try {
        const { year } = req.params;

        // Obtener una conexión a la base de datos de 2019
        const pool2019 = await getConnection2019();

        // Crear una solicitud de consulta
        const request = pool2019.request();

        // Definir un parámetro de entrada "Year"
        request.input('Year', year);

        // Ejecutar la consulta utilizando la consulta definida en queries2019
        const result = await request.query(queries2019.getComprasByYear);

        // Procesar los resultados y responder con los datos o un mensaje vacío
        const compras = result.recordset;
        // ...

        if (result.recordset.length === 0) {
            const info = { Message: "Sorry Data is Empty" };
            res.send(info);
        } else {
            res.send(result.recordset);
        }
    } catch (error) {
        res.status(500).send(error.message);
    }
}
```
En este código, getConnection2019 se utiliza para establecer una conexión con la base de datos de 2019. Luego, se crea una solicitud de consulta (request), se define el parámetro 'Year' con input, y se ejecuta la consulta utilizando query. Este flujo permite obtener datos específicos de la base de datos y responder a las solicitudes de los usuarios de manera adecuada.

## Contabilidad 
## Items 
## Ventas