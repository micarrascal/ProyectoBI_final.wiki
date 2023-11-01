
Proyecto BI Etapa 1

### Proceso de automatización del proceso de preparación de datos:(20%)

Herramientas usadas:
Pipeline
Flask
Python
Jupyter Notebook

- Se creo el pipeline para la preparación y transformación de datos
- Se eligió el modelo con mejores métricas que fue el SVM para hacer la exportación
- Se exportó el pipeline y el modelo



### (40%) Desarrollo de la aplicación y justificación

Front:

https://github.com/micarrascal/ProyectoBI_final/blob/main/Etapa%202/proyectoetapa2%203/index.html

Back: 

https://github.com/micarrascal/ProyectoBI_final/blob/main/Etapa%202/proyectoetapa2%203/server.py

Pipeline:

https://github.com/micarrascal/ProyectoBI_final/blob/main/Etapa%202/proyectoetapa2%203/mi_pipeline.pkl

Modelo:

Para el modelo se usó el algoritmo SVM que fue el algoritmo que mejor resultado nos dió en la etapa 1
https://github.com/micarrascal/ProyectoBI_final/blob/main/Etapa%202/proyectoetapa2%203/modelo_entrenado.pkl



Se hizo una aplicación web, en la que se recibe el input del texto y un archivo csv en caso de que sean muchos textos. En el primer caso, se retorna el valor del ODS hecho por el modelo, y en caso de que sea más de un texto, se exporta las predicciones en un archivo csv
Vista Principal:

![Screenshot 2023-10-31 at 6 40 45 PM](https://github.com/micarrascal/ProyectoBI_final/assets/47400746/76017ebb-9464-4b50-8a37-2691c04251cd)

Prueba con 1 solo texto: 

![Screenshot 2023-10-31 at 6 42 45 PM](https://github.com/micarrascal/ProyectoBI_final/assets/47400746/15bf15d7-be5c-4ff3-9188-e8e40224f4d4)

Mapa de actores actualizado: 
### (18%) Resultados. 

[Video
](https://drive.google.com/file/d/1c6u094SNJdiYRcPR1qNq8XpVuW4W9Xet/view?usp=drive_link)

(10%) Trabajo en equipo

 Líder de proyecto: Luimarco Carrascal
 Ingeniero de datos: Luimarco Carrascal, responsable del pipeline y exportación del modelo
 Ingeniero de software responsable del diseño de la aplicación y resultados: Isabel Carrascal, conexión de el modelo y el pipeline con la aplicación
 Ingeniero de software responsable de desarrollar la aplicación final: Isabel Carrascal, desarrollo de aplicación web que permite al usuario predecir el ODS mediante el input del texto.

(12%) Sustentación 

Archivo csv que dió la predicción del archivo sin etiquetas:
