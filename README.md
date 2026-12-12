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
