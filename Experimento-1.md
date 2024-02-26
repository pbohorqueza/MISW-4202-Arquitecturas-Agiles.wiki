## Resultados experimento 1

El log generado en el experimento puede ser consultado en la dirección:

http://ec2-35-170-224-6.compute-1.amazonaws.com:3000/logs

Los datos serializados en formato excel para su mejor lectura pueden ser consultados en exte excel:

[logs.xlsx](https://github.com/pbohorqueza/MISW-4202-Arquitecturas-Agiles/files/14400790/logs.xlsx)


Allí se pueden observar los logs generados, donde de manera aleatoría se generan errores 500.

El detalle de cada log de error tiene el siguiente formato en json:

```
{
    "log-timestamp": "2024-02-26 04:23:45.293048",
    "message": "error",
    "miliseconds-latency": "6.253",
    "status": "500",
    "status-timestamp": "2024-02-26 04:23:45.286795"
}
```

Para las rspuestas correctas se produce el siguiente log:

```
{
    "data": {
      "deporte": {
        "created_at": "2024-02-26T04:21:18",
        "descripcion": "Forward cause deep direction same occur use. Walk them fund history discuss trial stop. Poor hair direction recognize.",
        "id": 1,
        "nombre": "Jonathan Neal"
      },
      "deportista": {
        "created_at": "2024-02-26T04:21:44",
        "edad": 39,
        "entrenamientos": [
          
        ],
        "estatura": 185.0,
        "genero": "masculino",
        "id": 1,
        "nombre": "Michelle Mcbride",
        "peso": 60.0
      },
      "fecha": "2024-02-18T21:16:31.195975",
      "id": 1,
      "id_deporte": 1,
      "id_deportista": 1
    },
    "log-timestamp": "2024-02-26 04:23:50.355795",
    "message": "success",
    "miliseconds-latency": "21.043",
    "status": "200",
    "status-timestamp": "2024-02-26 04:23:50.334752"
  }
```

## Análisis de los datos.

De acuerdo a los ejemplos de logs anteriores, el valor que tendremos en cuenta es el número flotante de la llave **miliseconds-latency**
Este valor representa los milisigendos transcurridos entre el instante en que se produce la respuesta exitosa o de error del componente MonitoreoSaludDeportistas y el instante en que se genera el log para ser visualizado por el administrador.