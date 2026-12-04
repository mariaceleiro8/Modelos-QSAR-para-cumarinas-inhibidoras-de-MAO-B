# Modelos-QSAR-para-cumarinas-inhibidoras-de-MAO-B
Desarrollo de modelos QSAR para la optimización de cumarinas inhibidoras de MAO-B

## Base de datos
El primer paso en la creación de un modelo QSAR es generar una base
de datos sin errores y homogénea. Primeramente, incluiremos una serie de
compuestos químicos con un mismo mecanismo de acción frente a una diana; y sus
actividades experimentales analizadas bajo el mismo ensayo farmacológico. De esta
forma los datos serán más homogéneos y las relaciones entre ellos más directas.
Para crear una base de datos podemos incorporar los datos desde:
- Bases de datos públicas o privadas (NCI, NIST, WOMBAT, CambridgeSoft…)
- Base de datos propia
- Artículos en revistas de investigación

Diversos estudios han demostrado la importancia de la limpieza y curación de los
datos en el contexto de la modelización QSAR124. Esto se debe a que el tipo de
descriptores químicos que representa las estructuras tiene mucha más influencia en
la predicción del rendimiento de los modelos QSAR que la naturaleza de las técnicas
de optimización del mismo. Por lo tanto, pequeños errores estructurales dentro de un
conjunto de datos pueden dar lugar a importantes pérdidas de la capacidad
predictiva de los modelos QSAR.

## Cálculo de DM
Estas estructuras serán codificadas en código smiles para poder llevar a cabo el cálculo de DM como variables independientes en el cálculo de los modelos.
Dentro de los DM se seleccionaron Descriptores Dragon e Isida

## Selección de series de entrenamiento y validación
A la hora de formar las series de compuestos para elaborar nuestro modelo, es
importante saber que la serie de validación externa no requiere un número
predeterminado de moléculas, además, se eligen al azar e incluso pueden ser otras
diferentes a las que hemos escogido para formar nuestra base de datos. En cuanto a
la serie de validación interna, debe estar constituida por el 20% de la base de datos
total y ser representativa de la misma.

## Cálculo de modelos
A continuación, se llevó a cabo el proceso de selección de variables aplicando el
algoritmo "mínima Redundancia-Máxima Relevancia" (mRMR) basado en la
Correlación de Pearson y la Información Mutua. Así, se seleccionaron los 50
descriptores que menor correlación presentaban entre ellos y con los cuales
relacionaremos la actividad de los compuestos.

El siguiente paso se llevó a cabo haciendo uso del software Statistica 8.0 en la
aplicación Data Mining (DM).
Se trata de modelos que presentan estructuras en forma de árbol y que representan
conjuntos de decisiones. Estas decisiones dan lugar a reglas que nos permiten
clasificar conjuntos de datos. Los árboles de decisión se basan en la lógica de las
probabilidades aplicada a las alternativas de decisión. Así, el tronco del árbol va ser
el punto de partida y las ramas muestran la probabilidad del primer acontecimiento
en dos efectos posibles, algunos de los cuales conducen a otros acontecimientos de
probabilidad y a puntos de decisión.

## Conclusiones
Análisis de resultados para comparar que modelos nos permiten predecir mejor la actividad
de estos compuestos y la posible comparación con otro tipo de estudios como puede ser 
el docking que nos permita verificar nuestros resultados.
