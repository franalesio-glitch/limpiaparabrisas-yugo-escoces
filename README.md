# Limpiaparabrisas con yugo escocés

Una sola manivela mueve dos escobillas con barridos distintos: 116,7° la derecha y 90° la izquierda. Es un diseño propio, modelado en SolidWorks y analizado en Mathematica con cinemática del cuerpo rígido.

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

![Velocidad angular de las dos levas: los puntos de SolidWorks caen sobre las líneas del cálculo](imagenes/comparacion-solidworks.png)

| | Derecha: cálculo | Derecha: SolidWorks | Izquierda: cálculo | Izquierda: SolidWorks |
|---|---|---|---|---|
| Ángulo de barrido | 116,73° | 116,74° | 90,00° | 90,00° |
| Velocidad angular máxima | 5,95 rad/s | 5,95 rad/s | 3,67 rad/s | 3,67 rad/s |
| Aceleración angular máxima | 26,00 rad/s² | 26,01 rad/s² | 11,82 rad/s² | 11,83 rad/s² |

Los máximos difieren en menos de 0,1 %. En todo el recorrido, las curvas se separan menos de 1 % del valor máximo. La velocidad y la aceleración de SolidWorks salen de derivar el ángulo de cada leva, cuadro por cuadro.

## Cómo evolucionó el diseño

En la primera versión, h medía 10,1 mm. El barrido era de 152° y, en los extremos, la fuerza que empujaba la varilla de costado era unas 4 veces la fuerza útil (r/h, sin contar la fricción). Así, la varilla podía trabarse.

Para la segunda versión levanté los ejes, alargué las levas y agregué las dos guías. Esa relación bajó a 1,6 en la derecha y a 1 en la izquierda.

## Qué falta

- Dar juego a las guías y más margen a las ranuras, para poder fabricarlo.
- Calcular las fuerzas y elegir los materiales.

## Archivos

- [`calculos/Cinematica_limpiaparabrisas.pdf`](calculos/Cinematica_limpiaparabrisas.pdf): el análisis completo, para leer sin Mathematica.
- [`calculos/Cinematica_limpiaparabrisas.nb`](calculos/Cinematica_limpiaparabrisas.nb): el notebook original (Mathematica 13.1).
- [`cad/`](cad/): el ensamble (`Limpiaparabrisa.SLDASM`) y sus 8 piezas (SolidWorks 2023).

## Autoría

Hice el diseño mecánico, el modelo y el cálculo. Usé Claude, una IA, para revisar las cuentas, hacer las figuras y redactar los textos.
