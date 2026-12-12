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
