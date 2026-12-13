# Proyecto Semestral: Aislación térmica con materiales de cambio de fase (PCM)
 
### Información del curso
* **Universidad:** Pontificia Universidad Católica de Chile
* **Departamento:** Departamento de Ingeniería Química y Bioprocesos
* **Curso:** IIQ2003 – Fenómenos de Transporte
* **Semestre:** Segundo semestre de 2026
 
---
 
### Detalles de la entrega
* **Integrantes:** Victoria Baraqui Dalmazzo y Shanti Popovych
* **Profesor:** Felipe Huerta
* **Ayudante:** Clemente De Geyter
* **Fecha:** diciembre de 2026
 
---

## Descripción general
 
En Chile, el sector residencial es responsable del 15 % del consumo de energía del país y del 5 % de las emisiones de CO₂, y el 53 % de la energía de los hogares se destina a calefacción y climatización [1]. Además, el gasto de los hogares en aire acondicionado aumentó un 492 % entre 2018 y 2023 [2], más de cinco millones de viviendas fueron construidas sin las exigencias térmicas adecuadas [3] y 2025 fue el año más cálido en Chile desde 1961 [4]. Por esto, en verano el calor ingresa con facilidad a las viviendas y aumenta el uso de climatización.
 
Una alternativa para enfrentar este problema son los materiales de cambio de fase (PCM), que absorben calor latente al fundirse, manteniendo casi constante su temperatura, y lo liberan al solidificarse cuando baja la temperatura ambiente [5]. Al incorporar PCM en espuma de poliuretano (PU) [6], se obtiene un aislante que, además de frenar el paso del calor, lo almacena durante el día y lo libera de noche, funcionando como una "batería térmica" dentro del muro.
 
El objetivo de este proyecto es modelar la transferencia de calor transiente a través de un muro de espuma de poliuretano con PCM sometido a un día caluroso de verano en Santiago, y compararlo con un muro de la misma espuma sin PCM. El modelo se basa en el de Nandy *et al.* [6], que también se usa para validar el código, y se aplica al ciclo horario de temperatura medido en Santiago [7]. Con esto se cuantifica cuánto se reduce el calor que entra a la vivienda en las horas más calurosas y, a partir de ello, la electricidad de aire acondicionado y las emisiones de CO₂ que se evitarían. El proyecto se vincula con la meta de carbono neutralidad al 2050 de la Ley Marco de Cambio Climático [8] y con la nueva Reglamentación Térmica del MINVU, que en Santiago (zona térmica D) exige una transmitancia máxima de 0,80 W/(m²·K) en muros [9].

## Sistema modelado
 
El sistema es un muro de espesor $L = 0{,}1$ m de espuma de poliuretano impregnada con PCM (o, en el caso de referencia, de espuma de poliuretano sola), entre el aire interior de una vivienda y el aire exterior. El fenómeno de transporte es la transferencia de calor por conducción transiente a través del espesor del muro. No hay transporte de momentum ni de masa, ya que el muro es un sólido rígido y el PCM fundido queda atrapado en los poros de la espuma. En ambas caras hay intercambio de calor con el aire, lo cual entra como condición de borde.
 
<p align="center">
  <img src="./Imágenes/muro.png" alt="Esquema del muro" width="550"/>
</p>
 
Se usa la coordenada $x$ a lo largo del espesor, con $x = 0$ en la cara interior y $x = L$ en la exterior. El modelo es:
* **Unidimensional:** el espesor es unas 23 veces menor que la altura del muro ($L/H = 0{,}043$), por lo que la temperatura solo varía a través del espesor.
* **No estacionario:** la temperatura exterior cambia durante el día y el tiempo característico de conducción, $L^2/\alpha$, es de unas 7 h sin PCM y 17 h con PCM (sin considerar el calor latente), del mismo orden que el ciclo diario.
* **Se resuelve el perfil en $x$:** el número de Biot es mayor que 0,1 en ambas caras, por lo que la temperatura no es uniforme dentro del muro.

### Ecuación de gobierno
 
Se parte de la ecuación de conservación de energía [10], con un término fuente $S_L$ que representa el calor latente del PCM:
 
$$\rho\hat{c}_p\frac{\partial T}{\partial t} + \rho\hat{c}_p\left(v_x\frac{\partial T}{\partial x}+v_y\frac{\partial T}{\partial y}+v_z\frac{\partial T}{\partial z}\right) = k\frac{\partial^2 T}{\partial x^2} + k\left(\frac{\partial^2 T}{\partial y^2}+\frac{\partial^2 T}{\partial z^2}\right) + \mu\phi_v + S_L$$

### Supuestos
 
1. **Sin convección dentro del muro:** el PCM fundido queda atrapado en los poros, por lo que $\mathbf{v} = 0$ y no hay disipación viscosa.
2. **Transferencia unidimensional:** se desprecian los efectos de borde.
3. **Material homogéneo:** la espuma y el PCM están a la misma temperatura en cada punto y se tratan como un único continuo con $k$, $\rho$ y $\hat{c}_p$ constantes. Se desprecia la expansión de la parafina al fundirse y no hay otras fuentes de calor (la radiación solar actúa solo sobre la superficie).
4. **Término fuente del calor latente:** con la fracción líquida $F$ (0 si el PCM está sólido y 1 si está líquido), $S_L = -\rho L_f\,\partial F/\partial t$.
5. **Capacidad calorífica aparente:** la fusión depende solo de la temperatura local, $F = F(T)$, sin subenfriamiento. Por regla de la cadena, $\partial F/\partial t = (dF/dT)\,\partial T/\partial t$, y el calor latente se agrupa con el calor sensible.
 
Con estos supuestos se obtiene la ecuación de gobierno, equivalente a la ecuación (1) de Nandy *et al.* [6]:
 
$$\rho\thinspace \hat{c}_{p,ap}(T)\thinspace \frac{\partial T}{\partial t} = k\thinspace \frac{\partial^2 T}{\partial x^2}, \qquad 0 < x < L,\quad t > 0$$
 
donde la capacidad calorífica aparente, $\hat{c}_{p,ap}$, es igual a $\hat{c}_p$ fuera del rango de fusión y aumenta mucho dentro de él:
 
$$\hat{c}_{p,ap}(T) = (1-F)\thinspace \hat{c}_{p,s} + F\thinspace \hat{c}_{p,l} + L_f\thinspace N(T)$$
 
$$F(T) = \begin{cases} 0 & T < T_m - \Delta T \\ \dfrac{T - T_m + \Delta T}{2\thinspace \Delta T} & T_m - \Delta T \le T \le T_m + \Delta T \\ 1 & T > T_m + \Delta T \end{cases} \qquad N(T) = \frac{1}{\sqrt{2\pi}\thinspace (\Delta T/3)}\exp\left[-\frac{(T-T_m)^2}{2\thinspace (\Delta T/3)^2}\right]$$
 
$N(T)$ es una gaussiana de área 1, de modo que al fundirse por completo el material absorbe exactamente $L_f$. Como Nandy *et al.* no informan el rango de fusión, se supone $\Delta T = 2$ °C (fusión entre 23 y 27 °C), del orden de los usados en simulaciones de PCM en edificios [11]. Para el muro sin PCM, $L_f = 0$ y $\hat{c}_{p,ap} = \hat{c}_p$.
 
### Condiciones de borde e inicial
 
* **Cara interior ($x = 0$):** convección natural con el aire de la vivienda, a $T_{int} = 24$ °C, temperatura recomendada por el Ministerio de Energía para el verano [12]:
 
$$-k\frac{\partial T}{\partial x}\bigg|_{x=0} = h_{int}\big(T_{int} - T(0,t)\big)$$
 
* **Cara exterior ($x = L$):** convección natural y radiación con el ambiente:
 
$$-k\frac{\partial T}{\partial x}\bigg|_{x=L} = h_{ext}\big(T(L,t) - T_{ext}(t)\big), \qquad h_{ext} = h_{conv} + h_{rad}, \qquad h_{rad} = \varepsilon\sigma\big(T(L,t)+T_{ext}\big)\big(T(L,t)^2+T_{ext}^2\big)$$
 
* **Coeficientes de convección:** se calculan con la correlación de Churchill y Chu para una pared vertical (ecuaciones 5 y 6 de [6]), con propiedades del aire de CoolProp [13] evaluadas a la temperatura de película:
 
$$Nu = \left\lbrace 0{,}825 + \frac{0{,}387\thinspace Ra^{1/6}}{\left[1+(0{,}492/Pr)^{9/16}\right]^{8/27}}\right\rbrace ^2, \qquad Ra = \frac{g\beta|T_s - T_{aire}|H^3}{\nu\thinspace \alpha_{aire}}, \qquad h = \frac{Nu\thinspace k_{aire}}{H}$$

  Como dependen de la temperatura de la superficie, se recalculan en cada paso de tiempo.
* **Temperatura exterior:** en el caso de Santiago, $T_{ext}(t)$ se interpola linealmente de las temperaturas horarias medidas en la estación Quinta Normal el 27 de enero de 2025 [7] (entre 14,0 y 33,3 °C), y el ciclo se repite cada 24 horas. En el caso de validación, $T_{ext} = 35$ °C constante durante 8 horas [6].
* **Condición inicial:** $T(x,0) = T_{int}$. Para que los resultados no dependan de esta condición, el ciclo diario se repite hasta alcanzar un régimen periódico (cada día igual al anterior) y se analiza el último día. El muro sin PCM se simula durante 3 días y el muro con PCM durante 20, ya que dentro del rango de fusión su capacidad calorífica aparente es unas 22 veces mayor que $\hat{c}_p$ y su tiempo característico sube a unos 16 días.

### Parámetros
 
| Parámetro | Símbolo | Con PCM | Sin PCM | Fuente |
|---|---|---|---|---|
| Conductividad térmica | $k$ [W/(m·K)] | 0,187 | 0,041 | [6] |
| Densidad | $\rho$ [kg/m³] | 493 | 80 | [6] |
| Calor específico | $\hat{c}_p$ [J/(kg·K)] | 2340 | 1300 | [6] |
| Calor latente de fusión | $L_f$ [J/kg] | 82 459 | – | [6] |
| Temperatura de fusión | $T_m$ [°C] | 25 | – | [6] |
| Semiancho del rango de fusión | $\Delta T$ [°C] | 2 | – | Supuesto [11] |
| Espesor del muro | $L$ [m] | 0,1 | 0,1 | [6] |
| Altura del muro | $H$ [m] | 2,30 | 2,30 | [14] |
| Emisividad exterior | $\varepsilon$ [–] | 0,9 | 0,9 | [15] |
| Temperatura interior | $T_{int}$ [°C] | 24 (Santiago) / 20 (validación) | | [12] / [6] |

---
 
## Método numérico
 
### Elección del método
La ecuación de gobierno es una EDP parabólica (de difusión) no lineal, porque $\hat{c}_{p,ap}$ depende de la temperatura. Se resuelve con el método de diferencias finitas FTCS (*Forward Time, Centered Space*), visto en el módulo 4 del curso, por tres razones:
* La temperatura de cada nodo en el paso siguiente se calcula directamente con valores conocidos del paso anterior, sin resolver sistemas de ecuaciones ni iterar. Por eso la no linealidad se puede manejar de forma simple, evaluando $\hat{c}_{p,ap}$ con la temperatura del paso anterior.
* Permite incorporar sin dificultad condiciones de borde que cambian en el tiempo (la temperatura exterior horaria y coeficientes $h$ que dependen de la temperatura de la superficie).
* Su condición de estabilidad exige un paso de tiempo de algunos segundos, muy pequeño frente al ciclo diario, lo que además asegura una buena resolución temporal de la fusión del PCM.

### Discretización
El espesor del muro se divide en $n_x = 101$ nodos, con $\Delta x = L/(n_x-1) = 1$ mm. La derivada temporal se aproxima con una diferencia hacia adelante (primer orden) y la segunda derivada espacial con una diferencia central (segundo orden):
 
$$\frac{\partial T}{\partial t}\bigg|_i^j \approx \frac{T_i^{j+1} - T_i^j}{\Delta t}, \qquad \frac{\partial^2 T}{\partial x^2}\bigg|_i^j \approx \frac{T_{i+1}^j - 2T_i^j + T_{i-1}^j}{\Delta x^2}$$
 
Reemplazando en la ecuación de gobierno y despejando la temperatura en el paso siguiente, para los nodos interiores se obtiene:
 
$$T_i^{j+1} = T_i^j + \Delta t\thinspace \alpha_i^j\thinspace \frac{T_{i+1}^j - 2T_i^j + T_{i-1}^j}{\Delta x^2}, \qquad \alpha_i^j = \frac{k}{\rho\thinspace \hat{c}_{p,ap}(T_i^j)}$$
 
donde la difusividad $\alpha_i^j$ cambia en cada nodo y en cada paso según su temperatura.

Agrupando términos, la temperatura de cada nodo interior en el paso siguiente es una combinación de las temperaturas del nodo y de sus dos vecinos en el paso anterior:

$$T_i^{j+1} = a_i\thinspace T_{i-1}^j + b_i\thinspace T_i^j + c_i\thinspace T_{i+1}^j$$

con los coeficientes:

$$a_i = c_i = Fo_i = \frac{\alpha_i^j\thinspace \Delta t}{\Delta x^2}, \qquad b_i = 1 - 2\thinspace Fo_i$$

donde $Fo_i$ es el número de Fourier local de cada nodo. Como $\alpha_i^j$ depende de la temperatura, estos coeficientes cambian en cada nodo y en cada paso de tiempo. En el código, esto se escribe en forma matricial, como visto en el curso:
 
$$\mathbf{T}^{j+1} = \mathbf{T}^j + \Delta t\thinspace \boldsymbol{\alpha}^j \circ \left(\mathbf{A}\thinspace \mathbf{T}^j\right)$$
 
donde $\mathbf{A}$ es una matriz tridiagonal con coeficientes $1/\Delta x^2$, $-2/\Delta x^2$ y $1/\Delta x^2$ en las filas de los nodos interiores, y con las filas de los bordes en cero, ya que esos nodos se actualizan por separado.

### Condiciones de borde discretizadas
Las temperaturas de los nodos de los bordes se despejan de las condiciones de borde convectivas, aproximando la derivada con una diferencia de segundo orden hacia un lado:
 
$$\frac{\partial T}{\partial x}\bigg|_{x=0} \approx \frac{-3T_0 + 4T_1 - T_2}{2\Delta x}, \qquad \frac{\partial T}{\partial x}\bigg|_{x=L} \approx \frac{3T_N - 4T_{N-1} + T_{N-2}}{2\Delta x}$$
 
Reemplazando en las condiciones de borde y despejando:
 
$$T_0 = \frac{k(4T_1 - T_2) + 2\Delta x\thinspace h_{int}T_{int}}{3k + 2\Delta x\thinspace h_{int}}, \qquad T_N = \frac{k(4T_{N-1} - T_{N-2}) + 2\Delta x\thinspace h_{ext}T_{ext}}{3k + 2\Delta x\thinspace h_{ext}}$$
 
### Estabilidad
El método FTCS es estable si el número de Fourier cumple $`Fo = \alpha\thinspace \Delta t/\Delta x^2 \le 0{,}5`$ [15]. Como $`\hat{c}_{p,ap} \ge \hat{c}_p`$, la difusividad máxima ocurre fuera del rango de fusión, $`\alpha_{max} = k/(\rho\thinspace \hat{c}_p)`$. Se usa $`Fo = 0{,}45`$ con $`\alpha_{max}`$, lo que da:
* $`\Delta t = 2{,}78`$ s para el muro con PCM.
* $`\Delta t = 1{,}14`$ s para el muro sin PCM.

### Cálculo de las métricas
* **Flujo de calor hacia el interior:** $q(t) = k\thinspace \partial T/\partial x|_{x=0}$, calculado con la misma diferencia de segundo orden (positivo cuando el calor entra a la vivienda).
* **Energía que entra en la tarde:** se integra solo la parte positiva de $q(t)$ entre las 12:00 y las 20:00 del último día, con la regla del trapecio (np.trapezoid).
* **Reducción del calor:** $\text{reducción} = 100\thinspace \Delta Q/Q_{sin\ PCM}$ (en porcentaje).
* **Electricidad ahorrada y CO₂ evitado:** $E = \Delta Q/COP$, con $COP = 3{,}2$ [16], y $CO_2 = 0{,}2017\cdot E$ kgCO₂eq/kWh, factor de emisión del Sistema Eléctrico Nacional en 2024 [17].
* **Amortiguamiento:** reducción de la amplitud de la oscilación diaria del flujo respecto del muro sin PCM.

### Validación
* **Comparación con Nandy *et al.* [6]:** para poder verificar que los supuestos realizados fueran pertinentes, se resolvió el caso de Nandy *et al.* (20 °C interior, 35 °C exterior, 8 horas), concluyendo que las temperaturas finales del muro difieren en 1,1 °C o menos de las reportadas en su Figura 5.
* **Caso límite analítico:** para el muro sin PCM en estado estacionario, el flujo analítico $q = U\thinspace (T_{ext} - T_{int})$, con $U = 1/(1/h_{int} + L/k + 1/h_{ext}) = 0{,}324$ W/(m²·K), es de 4,859 W/m², frente a 4,855 W/m² del código (0,09 % de diferencia).

---

## Análisis de independencia de grilla
 
Se repitió el caso de Santiago para el muro con PCM con 26, 51, 101 y 201 nodos, manteniendo $`Fo = 0{,}45`$ (por lo que $`\Delta t`$ disminuye al aumentar el número de nodos). Se simularon 3 días, período en que el PCM ya se funde y solidifica, y se compararon tres resultados del tercer día:
 
| Nodos $`n_x`$ | PCM fundido máximo [%] | T máx. cara exterior [°C] | Amplitud del flujo interior [W/m²] |
|---|---|---|---|
| 26 | 41,71 | 28,631 | 0,0686 |
| 51 | 41,26 | 28,634 | 0,0695 |
| **101** | **41,04** | **28,636** | **0,0698** |
| 201 | 40,94 | 28,636 | 0,0699 |
 
**Criterio de convergencia:** se adoptó como criterio que la solución es independiente de la grilla cuando los resultados cambian menos de 1 % al duplicar el número de nodos, ya que diferencias de ese orden no cambian las conclusiones del modelo. Entre 101 y 201 nodos, la fracción fundida máxima cambia un 0,26 %, la amplitud del flujo un 0,10 % y la temperatura de la cara exterior no cambia, por lo que se usan **101 nodos**. 
<p align="center">
  <img src="./Resultados/independencia_grilla.png" alt="Independencia de grilla" width="400"/>
</p>
 
--- 
## Instrucciones para ejecutar el código

### Requisitos
* **Python** 3.14.8
* **NumPy** 2.5.4 (versión 2.0 o superior, por la función `np.trapezoid`)
* **Matplotlib** 3.11.2
* **CoolProp** 8.1.0

Las librerías se instalan con:
pip install -r requirements.txt

### Ejecución
1. Descargar el repositorio (botón verde **Code** → **Download ZIP**) y descomprimirlo.
2. Abrir `Proyecto_Fenomenos_final.ipynb` con Jupyter Notebook, JupyterLab o VS Code.
3. Ejecutar todas las celdas en orden (Kernel → Restart & Run All). La ejecución demora entre 5 y 15 minutos, según el computador.
4. Las figuras se guardan automáticamente en la carpeta Resultados.

### Funciones principales
* cp_ap: capacidad calorífica aparente del PCM (usa `F` y `N`).
* h_natural y h_radiacion: coeficientes de transferencia de calor en las caras del muro.
* actualizar_bordes: temperaturas de los nodos de borde según las condiciones de borde.
* flujo_interior: flujo de calor que entra a la vivienda.
* FTCS: avance de la solución en el tiempo con el método FTCS.

### Cómo cambiar los parámetros
Todos los parámetros se definen en la sección 1 del notebook. Por ejemplo:
* **Material:** `k`, `rho`, `cp_s`, `cp_l`, `L_f`, `T_m` y `DT` (muro con PCM) y `k_PU`, `rho_PU`, `cp_PU` (muro sin PCM).
* **Geometría:** espesor `L` y altura `H` del muro.
* **Temperatura interior:** `T_int` (en kelvin).
* **Clima:** las temperaturas horarias están en el arreglo `T_horas` (sección 4), por lo que se pueden reemplazar por datos de otro día o de otra ciudad.
Si se cambia el material, conviene revisar que el número de días simulados (`dias_PCM`) sea mayor que el tiempo característico del nuevo muro.
---
## Resultados

Todas las figuras se encuentran en la carpeta [Resultados](./Resultados).
 
### Flujo de calor hacia la vivienda
Sin PCM, el flujo sigue a la temperatura exterior: el calor entra durante la tarde, con un máximo cerca de las 18:30, y sale de noche. Con PCM, el flujo casi no varía en todo el día.
 
<p align="center">
  <img src="./Resultados/flujo_santiago.png" alt="Flujo de calor" width="550"/>
</p>
 
### Temperatura dentro del muro
Sin PCM, la variación de la temperatura exterior atraviesa todo el muro. Con PCM, el calor solo penetra los primeros centímetros y el resto del muro se mantiene dentro del rango de fusión (líneas segmentadas). Esto se explica con que el PCM absorbe el calor de la tarde fundiéndose, en lugar de calentarse, y lo libera de noche al solidificarse.
 
<p align="center">
  <img src="./Resultados/mapa_temperatura_santiago.png" alt="Mapa de temperatura" width="700"/>
</p>
 
### Cara interior y fracción fundida
Con PCM, la cara interior se mantiene cerca de 24,2 °C, mientras que sin PCM varía entre 22,4 y 25,7 °C. El PCM se funde entre un 19 y un 45 % y se recupera cada noche, por lo que funciona de forma estable día a día.
 
<p align="center">
  <img src="./Resultados/cara_interior_y_fusion.png" alt="Cara interior y fracción fundida" width="700"/>
</p>
 
### Métricas del caso de Santiago (último día, por m² de muro)
 
| Métrica | Sin PCM | Con PCM |
|---|---|---|
| Energía que entra en la tarde, 12:00 a 20:00 (kJ/m²) | 63,4 | 5,4 |
| Energía que entra en el día completo (kJ/m²) | 76,2 | 15,0 |
| Amplitud de la oscilación del flujo (W/m²) | 2,84 | 0,05 |
| Temperatura máxima de la cara interior (°C) | 25,7 | 24,2 |
| **Reducción del calor en la tarde** | | **91,5 %** |
| **Amortiguamiento del flujo** | | **98,4 %** |
| Electricidad ahorrada | | 0,0050 kWh/m² por día |
| CO₂ evitado | | 0,0010 kgCO₂eq/m² por día |
 
El ahorro absoluto es pequeño porque el muro de PU sin PCM ya aísla bien ($`U \approx 0{,}32`$ W/(m²·K), bajo el máximo de 0,80 W/(m²·K) de la zona D [9]). Por lo tanto, el aporte del PCM no es aislar más, sino amortiguar el calor de las horas más calurosas.
 
### Efecto de la temperatura interior
El buen desempeño a 24 °C se debe a que esa temperatura está dentro del rango de fusión y es casi igual a la temperatura exterior promedio (24,2 °C). Al bajar la temperatura interior, el beneficio disminuye: la reducción en la tarde cae a 53,7 % a 22 °C y a 14,8 % a 20 °C. Además, a 20 °C el muro con PCM deja entrar más calor que el muro sin PCM en el día completo, porque conduce el calor 4,6 veces mejor que el PU solo. Esto sugiere que el PCM es más efectivo cuando su temperatura de fusión es cercana a la temperatura a la que se mantiene la vivienda. En cambio, al variar $`\Delta T`$ entre 1 y 3 K, la reducción se mantiene sobre 90 %. 
<p align="center">
  <img src="./Resultados/escenario_temperatura_interior.png" alt="Efecto de la temperatura interior" width="450"/>
</p>
 
### Validación
Perfiles de temperatura cada una hora en el caso de Nandy *et al.* [6]. El muro con PCM se calienta más lento, porque parte del calor se usa en fundir el PCM.
 
<p align="center">
  <img src="./Resultados/validacion_perfiles.png" alt="Validación" width="700"/>
</p>
 
### Limitaciones del modelo
* No se considera la radiación solar directa sobre el muro, al igual que en [6]. Con sol, la cara exterior se calentaría más y el PCM podría fundirse por completo, por lo que los resultados son optimistas.
* Se supone una vivienda climatizada a temperatura constante, un solo día de calor repetido y propiedades constantes.
* Como mejoras, se propone incluir la radiación solar en la condición de borde exterior, simular un verano completo y evaluar una vivienda sin climatización con ventilación nocturna.
 
---
 
## Conclusiones
 
En régimen periódico, el muro de poliuretano con PCM redujo en un 91,5 % el calor que entra a la vivienda durante la tarde de un día caluroso en Santiago y mantuvo la cara interior a temperatura casi constante, al almacenar el calor como calor latente y liberarlo de noche. Sin embargo, este beneficio depende de que la temperatura de fusión del PCM esté cerca de la temperatura interior: a 20 °C, la reducción cae a 14,8 %. Como el muro de PU ya cumple holgadamente la Reglamentación Térmica, el ahorro absoluto es pequeño, por lo que el PCM no reemplaza la aislación, sino que la complementa. El modelo permite evaluar este tipo de soluciones antes de fabricarlas y puede extenderse a otros materiales, espesores o ciudades de Chile.
 
---

## Declaración de IA

Se utilizó la IA Claude para traspasar las ecuaciones del informe y la tabla de parámetros y métricas a formato código de README, para poder incluirlas en este texto. No se utilizó para derivar el modelo ni redactar este documento. 
* Prompt: "Dame todas las ecuaciones de este informe en formato readme para poder pegarlas en un repositorio de github. También dame la tabla de parámetros y de resultados de las métricas del informe." (junto al archivo del informe final).
* Detalle de uso: Las ecuaciones del modelo (balances, condiciones de borde e iniciales y la discretización numérica) fueron hechas por el grupo y luego escritas en el informe. La IA solo se usó para transcribirlas al sintaxis adecuado de modo que se vean correctamente en GitHub.
* Reflexión: La transcripción fue en general precisa y ahorró tiempo de formato, pero de igual manera se revisaron todas las ecuaciones para verificar que sean iguales a las del informe.

---
## Referencias bibliográficas
1. Ministerio de Energía, "Usos finales y curva de oferta de conservación de la energía en el sector residencial de Chile, 2018: Resumen ejecutivo", 2019. https://www.energia.gob.cl/sites/default/files/documentos/resumen_ejecutivo_caracterizacion_residencial_2018.pdf
2. P. Ortega, "Cambio climático: hogares chilenos suben en casi 500 % su gasto en aire acondicionado y demanda sigue al alza", La Tercera, 8 ene. 2024. https://www.latercera.com/pulso/noticia/cambio-climatico-hogares-chilenos-suben-en-casi-500-su-gasto-en-aire-acondicionado-y-demanda-sigue-al-alza/NU2GNKNHPVHIVCXTRJ5VCK3A6E/
3. C. Aguirre Núñez *et al.*, "Vivienda y pobreza energética en Chile: hacia una política integral de habitabilidad", Red de Pobreza Energética, Universidad de Chile, Policy Paper N.° 5, 2026. https://uchile.cl/noticias/243372/mas-de-cinco-millones-de-viviendas-en-chile-enfrentan-brechas-de-habitabili
4. S. Campos, "Récord en Chile: 2025 fue el año más cálido desde 1961 y se cumple racha de 15 años más calurosos de lo normal", Emol, 13 may. 2026. https://www.emol.com/noticias/Nacional/2026/05/13/1199914/meteorologia-2025-ano-mas-calido.html
5. I. Cartagenas, "Understanding Phase Change Materials (PCM)", Thermtest, 13 dic. 2024. https://thermtest.com/phase-change-material-pcm
6. A. Nandy, Y. Houl, W. Zhao y N.A. D'Souza, "Thermal heat transfer and energy modeling through incorporation of phase change materials (PCMs) into polyurethane foam", *Renewable and Sustainable Energy Reviews* 182, 113410 (2023). https://doi.org/10.1016/j.rser.2023.113410
7. Dirección Meteorológica de Chile, "Temperaturas máximas horarias, estación Quinta Normal (330020), 27-01-2025". https://climatologia.meteochile.gob.cl/application/diarioc/temperaturasMaximasHorarias/13/2025/01/27
8. Ley N.° 21.455: Ley Marco de Cambio Climático, Ministerio del Medio Ambiente, 13 jun. 2022. https://www.bcn.cl/leychile/navegar?idNorma=1177286
9. Ministerio de Vivienda y Urbanismo, "Actualización Reglamentación Térmica", DITEC-MINVU, nov. 2025. https://www.minvu.gob.cl/wp-content/uploads/2025/11/Actualizacion-RT_DITEC.pdf
10. R.B. Bird, W.E. Stewart y E.N. Lightfoot, *Fenómenos de transporte*, 2.ª ed., Limusa, México (2006).
11. G. Baudoin y G. van Moeseke, "Phase Change Materials in Buildings: Combined Optimisation of Melting-Peak Temperature and Melting Temperature Range", Université catholique de Louvain. https://research.dial.uclouvain.be/bitstreams/a0c13edc-b08e-476e-8e07-bb63e0e4de3a/download
12. Ministerio de Energía, "23 (simples) consejos para usar bien la energía". https://energia.gob.cl/noticias/nacional/23-simples-consejos-para-usar-bien-la-energia
13. I.H. Bell, J. Wronski, S. Quoilin y V. Lemort, "Pure and Pseudo-pure Fluid Thermophysical Property Evaluation and the Open-Source Thermophysical Property Library CoolProp", *Industrial & Engineering Chemistry Research* 53(6), 2498–2508 (2014). https://doi.org/10.1021/ie4033999
14. Ministerio de Vivienda y Urbanismo, Ordenanza General de Urbanismo y Construcciones, artículo 4.1.1. https://www.bcn.cl/leychile/navegar?idNorma=8201
15. T.L. Bergman, A.S. Lavine, F.P. Incropera y D.P. DeWitt, *Fundamentals of Heat and Mass Transfer*, 7.ª ed., Wiley, Hoboken (2011).
16. Ministerio de Energía, "Informe Técnico: Estándar Mínimo de Eficiencia Energética, Equipos de Aire Acondicionado", 2017. https://members.wto.org/crnattachments/2017/TBT/CHL/17_3062_00_s.pdf
17. Comisión Chilena del Cobre (Cochilco), "Emisiones de gases de efecto invernadero asociadas a la minería del cobre al año 2024", 2025. https://www.cochilco.cl/web/download/991/2025/15305/emisiones-de-gases-de-efecto-invernadero-asociadas-a-la-mineria-del-cobre-al-ano-2024.pdf
 
