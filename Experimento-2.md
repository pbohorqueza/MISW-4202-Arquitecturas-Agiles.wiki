## Análisis y resultados experimento 2

Link al archivo donde se pueden visualizar los logs previamente generados:

[Resultados](https://uniandes-my.sharepoint.com/:x:/g/personal/p_bohorqueza_uniandes_edu_co/ETCp-URBl_lBnUHCK7xVOLEBB32TZsijX1MplyIcpffIww?e=fLJuoO)

Allí se pueden observar los logs generados, donde de manera aleatoría se generan errores de acceso 401.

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

Para las respuestas correctas se produce el siguiente log:

```
[
    {
        "created_at": "2024-03-16T13:29:44",
        "historia_medica": "Poor method age international. Large beat pass include into purpose. Read scene thing wait.",
        "id": 1,
        "id_deportista": 717,
        "incapacidades": "Real dinner participant trip.",
        "lesiones": "General rate ahead expect skin behind daughter political."
    },
    {
        "created_at": "2024-03-16T13:29:44",
        "historia_medica": "Style activity food phone north court economy.",
        "id": 2,
        "id_deportista": 231,
        "incapacidades": "People between society buy paper.",
        "lesiones": "Serve long trade."
    },
   
```

## Análisis de los resultados.

Contrastando el archivo inicial de usuarios y sus niveles de acceso, hicimos la comparación para confirmar que únicamente a aquellos usuarios que contaran con la regla ‘perfil-deportivo/deportista/salud’ y accedieran al servicio de consulta de perfil deportivo se mostraría la data previamente cargada en la base de datos. De lo contrario observamos que a los usuarios que no contaran con los privilegios suficientes se les enviaría el mensaje de error y un código de estado 401





