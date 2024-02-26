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
