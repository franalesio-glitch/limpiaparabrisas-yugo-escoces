# Limpiaparabrisas con yugo escocés

Una sola manivela mueve dos escobillas con barridos distintos: 116,7° la derecha y 90° la izquierda. Es un diseño propio, modelado en SolidWorks y analizado en Mathematica con cinemática y dinámica del cuerpo rígido. Para moverlo hace falta un motor de unos 50 W.

![Vista general del mecanismo](imagenes/mecanismo.png)

## Cómo funciona

1. La manivela gira y su perno desliza por la ranura central, el yugo escocés. Así, la varilla va y viene con un movimiento armónico simple.
2. Dos guías fijas mantienen la varilla en línea recta.
3. En cada extremo, un perno de la varilla desliza por la ranura de una leva y la hace oscilar.
4. La leva, el brazo y la escobilla giran juntos, como un solo cuerpo rígido.

![Geometría y velocidades en la leva derecha](imagenes/leva-derecha.png)

## Datos

| | Derecha | Izquierda |
|---|---|---|
| Altura del eje de la leva sobre la varilla (h) | 24,64 mm | 40 mm |
| Distancia del eje a la punta de la escobilla | 556,27 mm | 556,27 mm |

La manivela mide 40 mm y gira a 7π/6 rad/s (35 rpm).

## El cálculo

La varilla se mueve según $x(t) = r\cos(\omega t - \pi)$, y el ángulo de cada leva con la vertical es $\Phi(t) = \arctan(x/h)$.

El perno no puede atravesar la pared de la ranura ni separarse de ella. Por eso, la velocidad tangencial de la leva en ese punto es la proyección de la velocidad de la varilla, y de ahí sale la velocidad angular:

$$\Omega(t) = \frac{v(t)\cos^2\Phi(t)}{h}$$

Con $\Omega$ y su derivada $\alpha$, la velocidad y la aceleración de la punta salen de las ecuaciones del cuerpo rígido:

$$\vec{v}_B = \vec{\Omega} \times \vec{r}_{OB}$$

$$\vec{a}_B = \vec{\alpha} \times \vec{r}_{OB} + \vec{\Omega} \times (\vec{\Omega} \times \vec{r}_{OB})$$

El vector $\vec{r}_{OB}$ va del eje de la leva a la punta de la escobilla. Como giran juntos, su ángulo con la horizontal es el de la leva menos una constante, $\beta(t) = \pi/2 + \Phi(t) - 0{,}237$:

![Ángulo de la leva y de la escobilla derecha](imagenes/escobilla-derecha.png)

### Lado izquierdo

El cálculo es el mismo, con h₂ = 40 mm y otra constante entre la leva y la escobilla. En la primera figura, α es un ángulo, no la aceleración angular.

![Geometría y velocidades en la leva izquierda](imagenes/leva-izquierda.png)

![Ángulo de la leva y de la escobilla izquierda](imagenes/escobilla-izquierda.png)

## Resultados

| | Derecha | Izquierda |
|---|---|---|
| Ángulo de barrido | 116,7° | 90° |
| Velocidad angular máxima | 5,95 rad/s | 3,67 rad/s |
| Aceleración angular máxima | 26,0 rad/s² | 11,8 rad/s² |
| Velocidad máxima de la punta | 3,31 m/s | 2,04 m/s |
| Aceleración máxima de la punta | 19,9 m/s² | 7,9 m/s² |

Las dos levas reciben el mismo movimiento de la varilla, así que la diferencia sale de h. Con una h más chica, la escobilla barre más, pero también se mueve más rápido y con más aceleración.

### Comparación con SolidWorks

Comparé el cálculo con un estudio de movimiento del ensamble en SolidWorks: 5 segundos y 1500 cuadros, con la manivela a 35 rpm.

| | Derecha: cálculo | Derecha: SolidWorks | Izquierda: cálculo | Izquierda: SolidWorks |
|---|---|---|---|---|
| Ángulo de barrido | 116,73° | 116,74° | 90,00° | 90,00° |
| Velocidad angular máxima | 5,95 rad/s | 5,95 rad/s | 3,67 rad/s | 3,67 rad/s |
| Aceleración angular máxima | 26,00 rad/s² | 26,01 rad/s² | 11,82 rad/s² | 11,83 rad/s² |

Los máximos difieren en menos de 0,1 %. En todo el recorrido, la diferencia es de menos de 1 % del valor máximo. La velocidad y la aceleración de SolidWorks salen de derivar el ángulo de cada leva, cuadro por cuadro.

## Fuerzas y potencia

Cada conjunto de leva, brazo y escobilla tiene una masa de 0,44 kg. Tuve en cuenta tres fuerzas: la del perno (F1), la del roce con el vidrio (Fv) y la reacción del pivote (Ro).

![Fuerzas sobre la leva derecha](imagenes/fuerzas-derecha.png)

La fuerza del perno sale de los momentos respecto del pivote, porque ahí Ro no interviene:

$$\vec{r}_{OA} \times \vec{F}_1 + \vec{r}_{OF} \times \vec{F}_v = I_{zz} \vec{\alpha}$$

La reacción sale de la derivada de la cantidad de movimiento:

$$\vec{R}_o = \frac{d\vec{Q}}{dt} - \vec{F}_1 - \vec{F}_v$$

El lado izquierdo se calcula igual. Así cambia la fuerza de cada perno en una vuelta de la manivela, a mitad de velocidad:

![Fuerza de cada perno en una vuelta de la manivela](imagenes/fuerzas-en-movimiento.gif)

El salto del medio es el roce, que cambia de sentido junto con la escobilla.

La derecha necesita hasta 71,4 N y la izquierda, 29,4 N. El eje de la derecha está más cerca de la varilla: por eso barre más, pero también acelera más y tiene menos palanca. Un 30 % más de barrido cuesta 2,4 veces la fuerza.

### Motor

A la manivela solo le llega la parte horizontal de las fuerzas de los dos pernos, porque la vertical la toman las guías. Con esa parte salen el momento en la manivela y la potencia:

$$M(t) = (F_{1x} + F_{2x}) r \sin(\omega t)$$

$$P(t) = \omega M(t)$$

F1 es la fuerza del perno derecho y F2, la del izquierdo (en el notebook, F1´).

| Valores máximos | Vidrio mojado (μ = 0,25) | Vidrio secándose (μ = 1,25) |
|---|---|---|
| Momento en la manivela | 3,6 N·m | 10,6 N·m |
| Potencia | 13,2 W | 38,9 W |

Con un margen del 25 % por los roces que no calculé, son unos 50 W.

### De dónde salen los datos

- **Masa e inercia:** del modelo de SolidWorks. La escobilla del modelo es una barra de acero maciza, más pesada que una real.
- **Rozamiento y carga de la escobilla:** de un [estudio publicado en *Lubricants* (2025, 13(7), 296)](https://www.mdpi.com/2075-4442/13/7/296). La carga va de 15 a 25 N/m; usé 20 N/m en los 0,42 m de la escobilla.
- **Lo que no incluye:** el peso, y el roce de los pernos y las guías.

## Cómo evolucionó el diseño

En la primera versión, h medía 10,1 mm. El barrido era de 152° y, en los extremos, la fuerza que empujaba la varilla de costado era unas 4 veces la fuerza útil (r/h, sin contar la fricción). Así, la varilla podía trabarse.

Para la segunda versión levanté los ejes, alargué las levas y agregué las dos guías. Esa relación bajó a 1,6 en la derecha y a 1 en la izquierda.

## Qué falta

- Dar juego a las guías y más margen a las ranuras, para poder fabricarlo.
- Elegir los materiales y dimensionar el brazo y los pernos con estas fuerzas.

## Archivos

- [`calculos/Cinematica_y_Dinamica_Limpiaparabrisas.pdf`](calculos/Cinematica_y_Dinamica_Limpiaparabrisas.pdf): el análisis completo, para leer sin Mathematica.
- [`calculos/Cinematica_y_Dinamica_Limpiaparabrisas.nb`](calculos/Cinematica_y_Dinamica_Limpiaparabrisas.nb): el notebook original (Mathematica 13.1).
- [`cad/`](cad/): el ensamble (`Limpiaparabrisa.SLDASM`) y sus 8 piezas (SolidWorks 2023).

## Autoría

Hice el diseño mecánico, el modelo y el cálculo. Usé Claude, una IA, como guía en la dinámica y para revisar las cuentas, hacer las figuras y redactar los textos.
