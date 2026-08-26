# Devolución — Cuestionario 0

**Estudiante:** URRUTIA, LEANDRO LORENZO
**Divergencia KL global:** 16.2

---

### Moneda

- Divergencia KL: 0.01565

**Tu respuesta:** [0.495, 0.495, 0.01]
> No hay información que indique que la moneda solo puede caer cara o seca, se deja cierta probabilidad marginal a que sea canto

**Respuesta de referencia:** [0.48, 0.52, 2e-07]
> Una moneda normal tiene dos caras, por lo que la probabilidad de que salga Anverso o Reverso es aproximadamente 0.5 cada una. Una vez cada 5 millones de tiradas queda en el borde.

### Cajas

- Divergencia KL: 1.585

**Tu respuesta:** [0.3333, 0.3333, 0.3333, 0]
> Se maximiza la incertidumbre. Se reparte la creencia en forma pareja, compatible con los datos considerarndo la información disponible"",

**Respuesta de referencia:** [0, 0, 1, 0]
> En este caso, por casualidad, el regalo se encontraba en la tercera caja (índice 2).

### Mentir

- Divergencia KL: 0.152

**Tu respuesta:** [0.05, 0.02, 0.9, 0.02, 0.01]
> La definición de la clase 1.1 del principio de no mentir se representa mejor por la opción 2, 
que representa el uso de la infomación disponible sin afirmar mas de lo que se conoce 
(repartiendo las creencias, máxima incertidumbre).Igual interpreto que la opción 0 incluye algo correcto aunque no considera la información disponible.
Asigno cierta probabilidad a las otras opciones, ya que no tengo certeza absoluta de que 
sean una definición matemática como dice la pregunta.

**Respuesta de referencia:** [0, 0, 1, 0, 0]
> Maximizar incertidumbre (entropía) dada la información disponible (restricciones) garantiza no mentir: decir que sabemos cuando no sabemos y decir que no sabemos cuando sí sabemos.

### Universos

- Divergencia KL: 0.0817

**Tu respuesta:** [0, 0.25, 0.25, 0, 0, 0.25, 0, 0.25, 0]
> A partir de lo expresado en la consigna puedo poner 0 en la opciones donde coincide Regalo  y Abren, ya que nunca van a mostar la caja que tiene el regalo.
Tambien pongo en 0 los casos adicionales donde abre caja 1, porque es la que reservamos y no pueden hacerlo. Reparto la creencia en el resto

**Respuesta de referencia:** [0, 0.1667, 0.1667, 0, 0, 0.3333, 0, 0.3333, 0]
> La realidad causal podría tener cualquier distribución que tenga 0 en los casos imposibles (Abren=1 es imposible porque la caja 1 está reservada; Regalo=1,Abren=1 y Regalo=2,Abren=2 y Regalo=3,Abren=3 son imposibles porque no se abre la caja con el regalo).
En este caso particular la referencia propone una realidad causal subyacente que tiene la misma distribución que la predicción de máxima incertidumbre (entropía) dada la información disponible (restricciones).

### Historia

- Divergencia KL: 1.322

**Tu respuesta:** [0.18, 0.18, 0.18, 0.4, 0.03, 0.03]
> En la introducción de la meteria se menciona que desde el siglo 18 se usa el mimso sistema de razonamiento en incertidumbre.
Pero no estoy seguro que esa sea el primer uso o solo se planteó y en la práctica se uso después, asi que reparto las probabilidades dando un poco mas a Siglo 18,
luego al 19, 20, 21 y menos al 17 y antes

**Respuesta de referencia:** [0, 0, 0, 1, 0, 0]
> Según nuestro conocimiento, el primer uso fue en el siglo 18, por el señor Bayes.

### Conjunta

- Divergencia KL: 0.074

**Tu respuesta:** [0.95, 0.05, 0]
> Esta igualdad se describe como descomposición condicional en la teórica. Asigno cierta probabilidad a A veces porque desconozco si existen excepciones

**Respuesta de referencia:** [1, 0, 0]
> Por la regla de la cadena de la probabilidad, cualquier distribución conjunta siempre puede factorizarse de manera exacta como el producto de una marginal y la condicional del resto de variables dadas las anteriores. Es una identidad algebraica universal.

### Independencia

- Divergencia KL: 1.078

**Tu respuesta:** [0.9, 0.5, 0.5]
> Se asume que P(A|B)=P(A) y no P(A|B)=P(B) como dice el enunciado. Se asume que si A es independiente de B, B es independiete de A, por lo tanto P(B|A)=P(B)
y la igualdad es cierta

**Respuesta de referencia:** [1, 0, 0]
> Si A es independiente de B, se cumple también que P(B|A) = P(B) y por lo tanto siempre se cumple la igualdad dada en el enunciado.

### Descomposiciones

- Divergencia KL: 0

**Tu respuesta:** [0, 0, 0, 0, 0, 0, 1, 0, 0]
> Hay N! combinaciones posibles

**Respuesta de referencia:** [0, 0, 0, 0, 0, 0, 1, 0, 0]
> Cada permutación produce una factorización única utilizando la regla de la cadena, por lo que existen N! descomposiciones posibles.

### Teorema de Bayes

- Divergencia KL: 0

**Tu respuesta:** [1, 0, 0]
> El denominadro representa al dato observado, que no depende de la hiopesis evaluada.

**Respuesta de referencia:** [1, 0, 0]
> El denominador del Teorema de Bayes es la verosimilitud marginal, P(Datos), calculada integrando todo el espacio de hipótesis.
Debido a que la hipótesis no es un parámetro de esa función, siempre es constante para las diferentes hipótesis.

### Predicciones

- Divergencia KL: 1.737

**Tu respuesta:** [0.3, 0.4, 0.3]
> No tengo claro si existir cierta dependencia entre los datos que imponga cierto orden

**Respuesta de referencia:** [0, 0, 1]
> Todas las descomposiciones generadas por la regla de la cadena son equivalentes y por lo tanto el orden temporal no juega ningún rol en el cálculo de la predicción conjunta.

### Valor de verdad

- Divergencia KL: 1.585

**Tu respuesta:** [0.3333, 0.3333, 0.3333]
> No se, se reparte la creencia en forma pareja

**Respuesta de referencia:** [1, 0, 0]
> Si una hipótesis asigna probabilidad nula a un dato que ha sido efectivamente observado, P(D|H)=0, por la regla de la cadena la predicción conjunta va a ser 0 siempre, P(Datos|H)=0, esa hipótesis se hace falsa para siempre, la creencia a posterior de esa hipótesis va a ser 0.

### Teorías causales

- Divergencia KL: 0

**Tu respuesta:** [0, 0, 1, 0, 0]
> Teniendo en cuenta que el modelo corresponde con la realidad cuasal siempre dará la mejor predicción, tal como se indica en la introducción teórica

**Respuesta de referencia:** [0, 0, 1, 0, 0]
> La predicción que el modelo hace de los datos, P(Datos|Modelo), en escala logarítmica y en tiempo infinito (ensamble o repeticiones del proceso) es precisamente el negativo de la entropía cruzada entre el proceso generativo de los datos P(Datos|Realidad) y las predicciones P(Datos|Modelo).
Sabemos que la entropía cruzada se minimiza cuando P(Datos|Modelo) = P(Datos|Realidad).

### Predicción e información

- Divergencia KL: 0.3219

**Tu respuesta:** [0.1, 0.1, 0.8]
> En una buena predicción ocurre aquello con mas probabilidad asignada, por lo que la información (sorpresa) es menor

**Respuesta de referencia:** [0, 0, 1]
> Una predicción perfecta agrega nula información.
Cuanto mejor se predice, menos información se obtiene.
Siempre.
Nunca ocurre lo contrario.

### Modelos e información

- Divergencia KL: 0.3219

**Tu respuesta:** [0.1, 0.1, 0.8]
> Dichos modelos estían asociados a la ocurrencia de los eventos menos problables, lo que indica mala predicción

**Respuesta de referencia:** [0, 0, 1]
> Queremos el modelo causal que predice perfectamente, que no recibe ningún tipo de información de Shannon.

### Evaluación de modelos

- Divergencia KL: 1.585

**Tu respuesta:** [0.3333, 0.3333, 0.3333]
> No se, se reparte la creencia en forma pareja

**Respuesta de referencia:** [0, 1, 0]
> Es posible que dos modelos causales alternativos tengan la misma distribución conjunta.
En esos casos no podemos distinguir cuál es el modelo correcto, porque ambos hacen las mismas predicciones.

### Contrafactuales

- Divergencia KL: 1.585

**Tu respuesta:** [0.3333, 0.3333, 0.3333]
> No se, se reparte la creencia en forma pareja

**Respuesta de referencia:** [1, 0, 0]
> Los contrafactuales siguen una lógica causal que puede incluirse en el modelo causal usando los mecanismos causales probabilísticos.
Ese modelo extendido contiene variables factuales y contrafactuales, y permite predecir cuál hubiera sido un resultado contrafactual dada la información factual.

### Diversificación

- Divergencia KL: 0

**Tu respuesta:** [0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0]
> Se asume que en las 10000 veces la apuesta es la misma. Se obtuvo por simulación, aunque se observa disminución continua del total

**Respuesta de referencia:** [0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0]
> El proceso de actualización de los recursos tiene una estructura multiplicativa.
La variable libre es la proporción de recursos que asignamos a Cara y Sello.
Los pagos que ofrece la casa de apuestas, en cambio, no cambian.
Al comparar el cociente entre dos riquezas generadas mediante dos estrategias de diversificación alternativas, los pagos de la casa de apuestas se cancelan.
La ecuación a optimizar es la media geométrica de la diversificación dada la probabilidad de la moneda.
En escala logarítmica tiene la estructura de la entropía cruzada, con el signo invertido.
Y eso se maximiza cuando la diversificación es igual a la probabilidad de la moneda.

### Apuesta individual

- Divergencia KL: 0

**Tu respuesta:** [1, 0]
> Según lo simulado el resultado es siempre pérdida

**Respuesta de referencia:** [1, 0]
> Aunque la esperanza aritmética es positiva, lo que importa individualmente es la tasa de crecimiento geométrica: (1.5)^0.5 * (0.6)^0.5 = sqrt(1.5 * 0.6) = sqrt(0.9) ≈ 0.9487 < 1.
La riqueza típica decrece ~5.1% por jugada.

### Teoría de Utilidad Esperada

- Divergencia KL: 1.585

**Tu respuesta:** [0.3333, 0.3333, 0.3333]
> No se, se reparte la creencia en forma pareja

**Respuesta de referencia:** [0, 0, 1]
> A pesar de que la esperanza de los recursos es positiva, la tasa de crecimiento de la riqueza a largo plazo es negativa.
Esto se puede ver en dos pasos, con un Sello y una Cara.
Cuando sale Sello pasamos de 100 a 60, y luego cuando sale Cara pasamos de 60 a 90.
Y como la moneda es normal, a largo plazo vamos a tener la misma cantidad de Caras y Sellos, y la riqueza decrece siempre.

### Fondo común

- Divergencia KL: 1.585

**Tu respuesta:** [0.3333, 0.3333, 0.3333]
> No se, se reparte la creencia en forma pareja

**Respuesta de referencia:** [0, 0, 1]
> Al poner los recursos en un fondo común y dividirlo en partes iguales, la tasa de crecimiento aumenta para todos los participantes.
A medida que el grupo es más grande, la tasa de crecimiento se parece más a la media aritmética, que es positiva, por lo que Sí conviene participar.

### Impuestos

- Divergencia KL: 1.585

**Tu respuesta:** [0.3333, 0.3333, 0.3333]
> No se, se reparte la creencia en forma pareja

**Respuesta de referencia:** [1, 0, 0]
> Cuando dejamos de aportar al fondo común se reduce la tasa de crecimiento del grupo del cual dependemos y con ella cae nuestra tasa de crecimiento.
Esto se observa matemática y numéricamente.

## Resumen

- **Divergencia KL global:** 16.2
- **Preguntas con divergencia KL infinita** (asignaste 0 a una opción con probabilidad de referencia positiva): 0 de 21
- **Preguntas sin distribución de creencias válida** (reemplazadas por máxima incertidumbre): 0 de 21