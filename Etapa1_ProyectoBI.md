
### Grupo 38
Isabel Carrascal
Luimarco Carrascal

## Caso a trabajar
La Organización de las Naciones Unidas (ONU) adopta, el 25 de septiembre del año 2015, la
Agenda 2030i para el desarrollo sostenible, cuyo fin es reducir la pobreza, garantizar acceso
a la salud y educación, buscar igualdad de género y oportunidades, disminuir el impacto
ambiental, entre otros. Esta agenda se basa en 17 objetivos de desarrollo sostenibleii (ODS)
y 169 metas (derivadas de los diferentes ODS).
Dentro del trabajo en conjunto de diferentes entes para alcanzar el cumplimiento de los
ODS, muchas entidades tienen como enfoque el seguimiento y la evaluación de las políticas
públicas y su impacto a nivel social. Este es el caso del Fondo de Poblaciones de las Naciones
Unidas (UNFPAiii) que, junto con entidades públicas y haciendo uso de diferentes
herramientas de participación ciudadana, busca identificar problemas y evaluar soluciones
actuales, relacionando la información con los diferentes ODS. En este contexto, uno de los            
procesos que requiere de un mayor esfuerzo es la clasificación de la información textual
que es recopilada, ya que es una tarea que consume gran cantidad recursos y para la cual
se requiere un experto. Es por esto que, en los últimos años, UNFPA ha venido trabajando,
en conjunto con la Universidad de los Andes, en la implementación de diferentes estrategias
de clasificación de textos, que les permitan hacer un análisis automatizado de opiniones
que representan la voz de los habitantes locales sobre problemáticas de su entorno
particular.
Para apoyar a UNFPA en este proceso se ha planteado el primer proyecto del curso, cuyo
objetivo es desarrollar un modelo de clasificación, con técnicas de aprendizaje
automático, que permita relacionar de manera automática un texto según los ODS. Al
igual que desarrollar una aplicación que facilite la interacción con el resultado de dicho
modelo. El modelo podrá ser utilizado entonces para la interpretación y análisis de la
información textual que es recopilada a través de diferentes fuentes por UNFPA en procesos
de planeación participativa para el desarrollo a nivel territorial.            

### Documento del Proyecto: 
[Proyecto BI Etapa 1.pdf](https://github.com/micarrascal/ProyectoBI_final/blob/main/Proyecto%20BI%20Etapa%201.pdf)

### Entendimiento del negocio y enfoque analítico.   (10%)
| Aspecto                                         | Descripción                                                                                                                                                                                                                                                                                                                                                         |
|-------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Oportunidad/problema Negocio**                | En el proyecto asignado, se abordan los Objetivos de Desarrollo Sostenible (ODS) 6, 7 y 16, que se refieren a agua limpia y saneamiento, energía asequible y no contaminante, y paz, justicia e instituciones sólidas, respectivamente. La relevancia de estos ODS en el contexto de Colombia se relaciona con la mejora de la calidad de vida, la sostenibilidad ambiental y la promoción de la paz y la justicia en el país. |
| **Enfoque analítico**                           | Para abordar la clasificación de textos relacionados con los ODS 6, 7 y 16, se propone utilizar técnicas de aprendizaje automático basadas en  Random Forest puede manejar datos de alta dimensión, lo que es común en el procesamiento de texto donde cada palabra o n-grama puede considerarse como una característica. Naive Bayes es conocido por su simplicidad y eficiencia, siendo una opción rápida para la clasificación de texto. Aunque asume independencia entre las características, en la práctica ha demostrado ser efectivo en tareas de clasificación de texto, donde esta independencia no siempre se cumple. SVM: Es eficaz tanto en clasificación binaria como multiclase, lo que lo hace adecuado para predecir varios SDG. |
| **Organización y rol dentro de ella**           | La organización que se beneficia con esta oportunidad es el Fondo de Poblaciones de las Naciones Unidas (UNFPA). La implementación de este proyecto contribuirá a los esfuerzos de UNFPA para evaluar y comprender mejor la percepción de la población local sobre cuestiones relacionadas con los ODS 6, 7 y 16. Esto permitirá a UNFPA tomar decisiones más informadas y estratégicas en su trabajo.                       |
| **Contacto con experto externo al proyecto**    | Se ha establecido contacto con los estudiantes del curso de estadística para colaborar en la Etapa 2 del proyecto. Los correos electrónicos de los estudiantes son ma.suarez2@uniandes.edu.co. La fecha de reunión con estos expertos externos está programada para el 12 de octubre y la comunicación se llevará a cabo a través de Zoom.                                                             |


 ### Entendimiento y preparación de los datos. (20%)

Notebook:  [Proyecto_BI_Etapa_1_datos__.ipynb](https://github.com/micarrascal/ProyectoBI_final/blob/main/Proyecto_BI_Etapa_1_datos__.ipynb)

Procesamiento de datos 

Limpieza y Tokenización: 

Se eliminaron etiquetas  y caracteres especiales. 

Se convirtió el texto a minúsculas y se tokenizó. 

Se eliminaron las stopwords y los tokens repetidos. 

Normalización y Conversión: 

Se eliminaron caracteres no ASCII. 

Se convirtieron números a su representación textual. 

Se realizó una segunda ronda de eliminación de puntuación. 

Stemming y Lemmatization: 

Se aplicó stemming (reducción a la raíz) y lemmatization (reducción a la forma base) a los tokens utilizando las bibliotecas spaCy y NLTK. 

 

Entrenamiento Word2Vec: 

Se entrenó un modelo Word2Vec con los textos procesados para obtener representaciones vectoriales de las palabras. 

Vectorización de Documentos: 

Se creó una función para obtener un vector por documento, promediando los vectores de las palabras que lo componen. 

Se aplicó la vectorización a cada documento en los dataframes. 

Preparación de Datos para el Modelo: 

Se estructuraron los datos en matrices de características (X) y etiquetas (y). 

Se dividió el dataset en conjuntos de entrenamiento y prueba para evaluar posteriormente el desempeño del modelo. 


### Modelado y evaluación.   (25%) 

Algoritmo 1 

RandomForest, implementado por Isabel Carrascal 

 

Hiperparametros: 

Se intentó utilizar GridSearchCV, pero el tiempo de ejecución era demasiado alto 

 

Por lo que se utilizó un RnaodmizedSearchCV, lo que redujo considerablemente el tiempo de ejecución 

 

Dio como resultados los hiperparametros más optimos: 

{'n_estimators': 500, 'min_samples_split': 2, 'min_samples_leaf': 2, 'max_features': 'auto', 'max_depth': None} 

 

Ejecución del RandomForestClassifier con los parametros por default  

 

 

Algoritmo 2 

Naive Bayes, implementado por Luimarco Carrascal 

Hiperparametros: en este caso se hizo una prueba implementando el algoritmo con el hiperparametro más óptimo, y dio un resultado muy similar al de dejarlo por default.  

 

Algoritmo 3 

SVM implementado por Isabel Carrascal 

 
### Resultados.  (15%) 

Random Forest implementado por Isabel Carrascal 

Métricas: 


Después de encontrar los hiperparametros más optimos: 

 

 

Si se compara con el modelo anterior vemos que si bien en accuracy y recall, no es significativa, sin embargo al ser mayores se utilizó para evaluar los resultados: 

Matriz de Confusión: 

 

Métricas: 

 

  

Random Forest: 

  

Con una precisión y recall del 78%, Random Forest proporciona una clasificación bastante equilibrada entre los tres ODS. Sin embargo, el ODS 6 tiene la mayor precisión del 84%, lo que indica una buena capacidad para identificar correctamente este ODS en particular. 

Esto sugiere que Random Forest podría ser una herramienta confiable para la clasificación inicial, pero podría necesitar refinamiento para mejorar la clasificación de los ODS 7 y 16. 

Naive Bayes implementado por Luimarco Carrascal 

 

 

 

 

 

  

Naive Bayes tiene una precisión y recall general más baja del 67%. No obstante, tiene un recall alto del 88% para el ODS 16, lo que indica una buena sensibilidad hacia este objetivo, aunque la precisión es solo del 56%. 

La baja precisión sugiere que Naive Bayes podría generar varios falsos positivos, lo que podría requerir una revisión manual adicional. Sin embargo, su alta sensibilidad hacia el ODS 16 podría ser útil en ciertos escenarios. 

SVM (Support Vector Machine): 

 

SVM (Support Vector Machine) 

 

 

  

SVM muestra el rendimiento más alto con una precisión y recall del 88%. Es especialmente robusto en la clasificación del ODS 6 con una precisión del 96%. 

Este rendimiento sugiere que SVM podría ser el modelo más confiable para la clasificación automática de textos según los ODS, permitiendo una identificación precisa y una reducción en la necesidad de revisión manual. 

Recomendaciones y Conclusiones: 

  

SVM parece ser el modelo más prometedor para este proyecto, con una alta precisión y recall en la clasificación de textos según los ODS. Podría ser la opción principal para implementar en el sistema de clasificación automática. 

Random Forest también muestra un rendimiento decente y podría beneficiarse de una optimización adicional de hiperparámetros o de una revisión de los datos de entrada para mejorar su rendimiento, especialmente en los ODS 7 y 16. 

Naive Bayes, aunque tiene un rendimiento inferior, podría ser útil en escenarios donde el recall es más crítico, especialmente para el ODS 16. Sin embargo, la baja precisión indica que podría no ser adecuado para una clasificación precisa sin revisión manual adicional. 

La implementación de SVM podría ayudar significativamente a UNFPA en la clasificación automática de textos, facilitando la identificación de temas críticos relacionados con los ODS y permitiendo una evaluación más eficiente de las políticas públicas y las intervenciones relacionadas. 

###  Mapa de actores relacionado con un producto de datos creado con el modelo analítico construido.  (10%)

| Rol dentro de la Organización                        | Tipo de Actor | Beneficio                                                                                                                                                     | Riesgo                                                                                                                                        |
|------------------------------------------------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| Dirección de Análisis de Políticas Públicas         | Usuario-Cliente | Acceso a un análisis automatizado y estructurado de la información textual, facilitando la evaluación de políticas públicas en relación con los ODS.         | Interpretación incorrecta de los resultados debido a una clasificación errónea, lo que podría llevar a decisiones políticas desinformadas.     |
| Departamento de Finanzas                             | Financiador     | Mejora de la eficiencia en el análisis de datos, permitiendo una asignación de recursos más informada para proyectos que apoyan los ODS.                       | Inversión en un modelo que podría no proporcionar los insights esperados, desviando fondos de otros proyectos potencialmente impactantes.      |
| Departamento de TI                                   | Proveedor       | Oportunidad para desarrollar y mantener una plataforma analítica avanzada, promoviendo la innovación tecnológica dentro de la organización.                     | Manejo incorrecto de los datos o fallos en la seguridad de la plataforma que podrían comprometer la privacidad y la integridad de los datos.   |
| Equipos de Trabajo en ODS                            | Beneficiado     | Obtención de insights valiosos de las opiniones y feedback de los habitantes locales, enriqueciendo el entendimiento y la planificación en torno a los ODS.     | Dependencia excesiva en el modelo automatizado podría ignorar aspectos cualitativos críticos o insights que requieran una interpretación humana más profunda. |
| Equipos de Investigación de la Universidad de los Andes | Colaborador    | Oportunidad para aplicar y evaluar estrategias de clasificación de textos en un escenario real, contribuyendo al avance de la investigación en NLP y aprendizaje automático. | Resultados insatisfactorios del modelo podrían afectar la reputación y la confianza en futuras colaboraciones entre la universidad y organizaciones externas.    |

###  Trabajo en equipo  (8%)

Líder de Proyecto (Luimarco Carrascal): 

Planificación y Gestión del Proyecto: 

Definir el alcance, los objetivos, los entregables y los plazos del proyecto. 

Desarrollar y mantener un plan de proyecto detallado, incluyendo la asignación de recursos y el cronograma de actividades. 

Comunicación y Colaboración: 

Actuar como punto de contacto principal entre los stakeholders, los equipos de proyecto y los colaboradores externos. 

Líder de Negocio (Luimarco Carrascal): 

 

Recopilar y analizar los requerimientos de negocio relacionados con el modelo de clasificación y su aplicación en el apoyo a los ODS. 

Trabajo en conjunto de la revisión y preparación de datos sea coherente con el negocio 

Implementación de 1 algoritmo del modelo Naive Bayes 

Revisión de resultados del modelo implementado 

 

Líder de Datos (Isabel Carrascal): 

Gestión y Preparación de Datos: 

Supervisar la recolección, limpieza y transformación de los datos textuales que serán utilizados para entrenar y validar el modelo. 

 

Líder de Analítica (Isabel Carrascal): 

Desarrollo y Optimización de 2 algoritmos del modelo 

Análisis de Resultados y Reporting de los algoritmos utilizados 

Analizar y presentar los resultados obtenidos por el modelo, proporcionando insights y recomendaciones basadas en los datos. 

 

 ###  Sustentación y evaluación del aporte individual 12%)

Para el archivo de predicción de los datos no etiquetados, se uitlizo una técnica de aprendizaje semi-supervisado. 

Se hizo la exportación del archivo .csv y se adjunto en la carpeta del proyecto enviada 
y se encuentra en el repositorio, el archivo se llama [SplitSemiEtiquetastest_cat_6716.csv](https://github.com/micarrascal/ProyectoBI_final/blob/main/SplitSemiEtiquetastest_cat_6716.csv)
 

Video:
https://drive.google.com/file/d/1Y2gbm5MYxXzLS3o9F4VnXMeJgpZxC0GS/view?usp=sharing