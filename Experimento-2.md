## Análisis y resultados experimento 2

Link al archivo donde se pueden visualizar los registros cargados en base de datos y que son de insumo para la realización del experimento:

[Usuarios Precargados](https://uniandes-my.sharepoint.com/:x:/g/personal/p_bohorqueza_uniandes_edu_co/ETCp-URBl_lBnUHCK7xVOLEBB32TZsijX1MplyIcpffIww?e=fLJuoO)

Allí se pueden observar la data con la que se va a realizar las pruebas de este experimento, donde de manera aleatoria se estos no cuentan con el nivel de acceso requerido para poder obtener el recurso, por lo que obtendrá un código de error 401.


### Resultados del experimento

En la realización del experimento se genera un archivo con los resultados obtenidos de cada solicitud al recurso, para un total de 1000 solicitudes y ningún usuario repitió la solicitud, y estas son presentada en los siguientes gráficos:

### Resultado del experimento
[Resultados](https://uniandes-my.sharepoint.com/:x:/r/personal/p_bohorqueza_uniandes_edu_co/Documents/[Resultados_Experimento2.xlsx](https://uniandes-my.sharepoint.com/:x:/r/personal/p_bohorqueza_uniandes_edu_co/Documents/Resultados_Experimento2.xlsx?d=w44f9a930974141f99d41c22bbc5538b1&csf=1&web=1&e=Icn8wA)?d=w44f9a930974141f99d41c22bbc5538b1&csf=1&web=1&e=Icn8wA)


### Solicitudes realizadas al servicio
![solicitudes_http](https://github.com/pbohorqueza/MISW-4202-Arquitecturas-Agiles/assets/142164473/cec1c2e3-6819-476b-b931-f8d870ba4e60)

### Diagrama de Torta de Solitudes Exitosas y Fallidas
![porcentaje_solicitudes_http](https://github.com/pbohorqueza/MISW-4202-Arquitecturas-Agiles/assets/142164473/eb8e5d40-aed3-45b9-b368-c1cd0e79603b)

### Listado de Usuario con reglas correcta e incorrecta

![validacion_usuarios_tabla](https://github.com/pbohorqueza/MISW-4202-Arquitecturas-Agiles/assets/142164473/52a443f4-70f5-4842-85f1-bf4ef4ad1010)

Se marca en rojo los usuarios que no tienen permiso para acceder al recurso y que trató de hacer el acceso a dicho recurso, así mismo se marca en verde los usuarios que si tienen el permiso para acceder al recurso y accedieron a este exitosamente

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





