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

| Aspecto                                         | Descripción                                                                                                                                                                                                                                                                                                                                                         |
|-------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Oportunidad/problema Negocio**                | En el proyecto asignado, se abordan los Objetivos de Desarrollo Sostenible (ODS) 6, 7 y 16, que se refieren a agua limpia y saneamiento, energía asequible y no contaminante, y paz, justicia e instituciones sólidas, respectivamente. La relevancia de estos ODS en el contexto de Colombia se relaciona con la mejora de la calidad de vida, la sostenibilidad ambiental y la promoción de la paz y la justicia en el país. |
| **Enfoque analítico**                           | Para abordar la clasificación de textos relacionados con los ODS 6, 7 y 16, se propone utilizar técnicas de aprendizaje automático basadas en  Random Forest puede manejar datos de alta dimensión, lo que es común en el procesamiento de texto donde cada palabra o n-grama puede considerarse como una característica. Naive Bayes es conocido por su simplicidad y eficiencia, siendo una opción rápida para la clasificación de texto. Aunque asume independencia entre las características, en la práctica ha demostrado ser efectivo en tareas de clasificación de texto, donde esta independencia no siempre se cumple. SVM: Es eficaz tanto en clasificación binaria como multiclase, lo que lo hace adecuado para predecir varios SDG. |
| **Organización y rol dentro de ella**           | La organización que se beneficia con esta oportunidad es el Fondo de Poblaciones de las Naciones Unidas (UNFPA). La implementación de este proyecto contribuirá a los esfuerzos de UNFPA para evaluar y comprender mejor la percepción de la población local sobre cuestiones relacionadas con los ODS 6, 7 y 16. Esto permitirá a UNFPA tomar decisiones más informadas y estratégicas en su trabajo.                       |
| **Contacto con experto externo al proyecto**    | Se ha establecido contacto con los estudiantes del curso de estadística para colaborar en la Etapa 2 del proyecto. Los correos electrónicos de los estudiantes son ma.suarez2@uniandes.edu.co. La fecha de reunión con estos expertos externos está programada para el 12 de octubre y la comunicación se llevará a cabo a través de Zoom.                                                             |


(20%) Entendimiento y preparación de los datos. 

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


(25%) Modelado y evaluación.  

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

 

 

Video:
https://drive.google.com/file/d/1Y2gbm5MYxXzLS3o9F4VnXMeJgpZxC0GS/view?usp=sharing