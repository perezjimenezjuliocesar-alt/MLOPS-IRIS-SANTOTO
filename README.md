# MLOps Open Source - Santoto

## Estandarización de Pipelines y Control de Calidad de Datos

**Especialización en Ciencia de Datos**  
**Seminario de Grado II**  
**Universidad Santo Tomás**

\---

# Descripción

Este proyecto implementa un pipeline reproducible para el entrenamiento de un modelo de Machine Learning utilizando el conjunto de datos **Iris**.

El objetivo es aplicar conceptos de **MLOps**, automatizando el flujo de preparación de datos, validación de calidad, entrenamiento del modelo, registro de experimentos mediante MLflow y pruebas automatizadas.

El pipeline fue desarrollado siguiendo las buenas prácticas de reproducibilidad propuestas en el laboratorio **MLOps Open Source - Santoto**.

\---

# Objetivos

* Automatizar el pipeline de entrenamiento mediante un único comando.
* Validar la calidad de los datos antes del entrenamiento.
* Garantizar la reproducibilidad del experimento.
* Registrar métricas y parámetros con MLflow.
* Documentar completamente el proceso para que pueda ser reproducido por un tercero.

\---

# Tecnologías utilizadas

* Python 3.13
* MLflow
* Scikit-Learn
* Pandas
* Pytest
* Joblib
* Visual Studio Code

\---

# Estructura del proyecto

```text
MLOPS-IRIS-SANTOTO
│
├── data
│   └── processed
│       ├── train.csv
│       └── test.csv
│
├── mlruns
│
├── models
│   └── model.pkl
│
├── src
│   ├── prepare.py
│   ├── train.py
│   └── validate\_data.py
│
├── tests
│   └── test\_model.py
│
├── data\_contract.json
├── README.md
├── requirements.txt
├── run\_pipeline.py
└── mlflow.db
```

\---

# Creación del entorno

# 1\. Crear el entorno virtual



Como primer paso se creó un entorno virtual con el propósito de aislar todas las dependencias del proyecto y garantizar que el desarrollo y la ejecución del pipeline se realicen en un ambiente controlado e independiente del sistema operativo. Esto evita conflictos entre versiones de librerías instaladas en otros proyectos y facilita la reproducibilidad del trabajo por parte de otros usuarios.



Se abrió una terminal en Visual Studio Code y se ejecutó el siguiente comando:



py -m venv .venv



Posteriormente, el entorno virtual fue activado mediante el comando:



.\\.venv\\Scripts\\Activate



Una vez activado, la terminal mostró un indicador similar al siguiente:



(.venv) PS C:\\MLOPS-IRIS-SANTOTO>



La aparición del prefijo (.venv) confirma que todas las operaciones posteriores se ejecutarán dentro del entorno virtual del proyecto.



# 2\. Instalación de las dependencias



Con el entorno virtual activo, se instalaron todas las librerías necesarias para el funcionamiento del proyecto utilizando el archivo requirements.txt, el cual contiene la lista de dependencias requeridas.



py -m pip install -r requirements.txt



Este procedimiento garantiza que cualquier persona que descargue el proyecto pueda instalar exactamente las mismas versiones de las librerías utilizadas durante el desarrollo, asegurando la reproducibilidad del pipeline.



Ejecución del proyecto

Paso 1. Preparación de datos



La primera etapa del pipeline corresponde al preprocesamiento del conjunto de datos Iris.



Para ello se ejecutó el siguiente comando:



py src\\prepare.py



# Este script realiza automáticamente las siguientes actividades:



Carga el conjunto de datos Iris.

Organiza las variables del dataset.

Divide los datos en un conjunto de entrenamiento (80 %) y uno de prueba (20 %).

Guarda ambos conjuntos dentro de la carpeta data/processed.



# Al finalizar la ejecución se obtuvo una salida similar a la siguiente:



Cargando dataset Iris...

Preparación de datos finalizada.

Registros entrenamiento : 120

Registros prueba        : 30

# 

# Como resultado del proceso se generaron los archivos:



data/processed/train.csv

data/processed/test.csv



Esta etapa garantiza que el modelo siempre trabaje sobre datos previamente preparados y estructurados de manera consistente.



Paso 2. Validación de datos



Antes del entrenamiento del modelo se implementó un proceso de control de calidad sobre los datos de entrada.



Para ello se ejecutó el siguiente comando:



py src\\validate\_data.py



Este módulo realiza diferentes verificaciones que permiten detectar errores antes del entrenamiento del modelo. Entre ellas se encuentran:



Validación de los tipos de datos.

Verificación de ausencia de valores nulos.

Comprobación de rangos permitidos para cada variable.

Validación de las clases permitidas para la variable objetivo.

Confirmación de la existencia de todas las columnas requeridas.



# La salida obtenida fue la siguiente:



Validación exitosa: train.csv

Validación exitosa: test.csv



Todos los datos cumplen las reglas de calidad.



La implementación de estas validaciones constituye una buena práctica dentro de MLOps, ya que evita entrenar modelos utilizando información incompleta o inconsistente.



Paso 3. Entrenamiento del modelo



Una vez validados los datos, se procedió al entrenamiento del modelo de Machine Learning.



Para ello se ejecutó:



py src\\train.py



Durante esta etapa el sistema realiza automáticamente las siguientes tareas:



Carga los conjuntos de entrenamiento y prueba.

Construye un modelo Random Forest.

Entrena el algoritmo utilizando los datos de entrenamiento.

Evalúa el desempeño mediante las métricas Accuracy y F1-score.

Guarda el modelo entrenado para futuras inferencias.

Registra automáticamente el experimento en MLflow.

# 

# La ejecución produjo un resultado similar al siguiente:



Entrenamiento finalizado.

Accuracy : 0.9000

F1 Score : 0.8997

Modelo almacenado en:

models/model.pkl

Run ID:

3959cabac784ef897adb59156ed353d



Los resultados obtenidos evidencian un desempeño adecuado del modelo, alcanzando una precisión del 90 % sobre el conjunto de prueba.



Visualización de MLflow



Con el objetivo de registrar y monitorear los experimentos realizados, se utilizó MLflow como herramienta de seguimiento.



Para ello se abrió una segunda terminal, se activó nuevamente el entorno virtual y posteriormente se ejecutó el siguiente comando:



.\\.venv\\Scripts\\Activate



Posteriormente se inició el servidor de MLflow:



mlflow ui --backend-store-uri sqlite:///mlflow.db --port 5000



# La terminal mostró un mensaje similar al siguiente:



INFO: Uvicorn running on



http://127.0.0.1:5000



Posteriormente se abrió el navegador en la dirección:



http://localhost:5000



Desde esta interfaz fue posible visualizar el experimento denominado:



Proyecto\_Final\_Grado



# Dentro del experimento quedaron registrados automáticamente:



Accuracy.

F1 Score.

Parámetros utilizados durante el entrenamiento.

Modelo entrenado.

Identificador único del experimento (Run ID).



MLflow permite mantener un historial completo de los experimentos realizados, facilitando la comparación entre diferentes ejecuciones y garantizando la trazabilidad del proceso.



Ejecución del pipeline completo



Como parte de la automatización solicitada en la actividad, se implementó un script que permite ejecutar todo el flujo de trabajo mediante un único comando.



py run\_pipeline.py



# Este script automatiza completamente las siguientes etapas:



Preparación de datos.

Validación de calidad.

Entrenamiento del modelo.

Registro del experimento en MLflow.

Ejecución de pruebas automatizadas.



La automatización del pipeline constituye uno de los principios fundamentales de MLOps, ya que disminuye la intervención manual, reduce errores operativos y garantiza la repetibilidad del proceso.



# Ejecución de pruebas automatizadas



Con el propósito de verificar el correcto funcionamiento del proyecto se implementaron pruebas automatizadas utilizando Pytest.



Para ejecutarlas se utilizó el siguiente comando:



py -m pytest tests/ -v



La salida esperada fue:



======================



8 passed



======================



Las pruebas verifican el correcto funcionamiento de los componentes principales del proyecto antes de su utilización en producción, incrementando la confiabilidad del pipeline implementado.



Validaciones implementadas



# El archivo:



validate\_data.py



implementa un conjunto de reglas destinadas a garantizar la calidad de los datos antes del entrenamiento del modelo.



# Las validaciones realizadas son las siguientes:



Validación	Explicación

Tipos	Verifica que todas las variables numéricas realmente contengan valores numéricos.

Valores nulos	Comprueba que el conjunto de datos no contenga información faltante.

Rangos	Valida que los valores de cada variable se encuentren dentro de límites lógicos previamente definidos.

Dominio	Garantiza que la variable species únicamente contenga las clases 0, 1 y 2.

Columnas	Comprueba que el dataset incluya todas las variables requeridas para el entrenamiento.



Estas verificaciones constituyen un mecanismo de control de calidad previo al entrenamiento del modelo.



Contrato de Datos

# 

# El archivo:



data\_contract.json



corresponde al contrato oficial de datos que será utilizado durante futuras inferencias del modelo.



Este documento define de manera formal:



El tipo de dato esperado para cada variable.

Las variables obligatorias.

Los rangos permitidos.

Un ejemplo de entrada válida.

Un ejemplo de entrada inválida.



La utilización de un contrato de datos permite garantizar la consistencia de la información recibida por el modelo y facilita la integración con otros sistemas.



# Resultados obtenidos



El algoritmo seleccionado para la clasificación fue:



RandomForestClassifier



Este algoritmo fue elegido debido a su capacidad para obtener buenos resultados en problemas de clasificación multiclase y por su resistencia al sobreajuste.



# Los resultados registrados en MLflow fueron los siguientes:



Métrica	Valor	Interpretación

Accuracy	0.9000	El modelo clasificó correctamente el 90 % de las observaciones del conjunto de prueba.

F1 Score	0.8997	Existe un equilibrio adecuado entre precisión y sensibilidad, indicando un modelo robusto y confiable.



Los resultados obtenidos demuestran que el modelo presenta un desempeño satisfactorio para el conjunto de datos utilizado.



Evidencias de ejecución



Durante el desarrollo de la actividad se verificó el correcto funcionamiento de cada una de las etapas del pipeline implementado.



# Las evidencias obtenidas corresponden a:



Preparación satisfactoria del conjunto de datos.

Validación de calidad de los datos de entrada.

Entrenamiento exitoso del modelo Random Forest.

Registro automático del experimento en MLflow.

Almacenamiento del modelo entrenado para futuras inferencias.

Ejecución satisfactoria de las pruebas automatizadas, verificando la estabilidad del proyecto.



Cada una de estas evidencias demuestra que el pipeline desarrollado cumple con los principios fundamentales de MLOps relacionados con automatización, control de calidad, trazabilidad, reproducibilidad y documentación del proceso.

# 

# Autor



Julio Cesar Pérez Jiménez

