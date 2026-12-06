# Parte 5: Bioinformática Estructural (Unidad 4) — LbotPBP1

En esta etapa se realizó el modelado tridimensional y el análisis estructural de la proteína de unión a feromonas **LbotPBP1** (*Lobesia botrana* Pheromone Binding Protein 1) siguiendo la guía práctica de la asignatura ICQ-451.

## Metodología realizada
1. **Modelado por Homología (SWISS-MODEL):** Se predijo la estructura 3D utilizando como molde experimental la estructura cristalográfica `4inx.1.A` (en complejo con el ligando *(Z,Z)-11,13-hexadecadienal*, identidad $60.71\%$) y se verificó su calidad estereoquímica mediante el gráfico de Ramachandran ($97.83\%$ en regiones favorecidas y $0.00\%$ de *outliers*).
2. **Predicción *de novo* por Inteligencia Artificial (AlphaFold2 / ColabFold):** Se generó el modelo tridimensional completo a partir de la secuencia de aminoácidos de LbotPBP1, identificando la hélice N-terminal correspondiente al péptido señal.
3. **Visualización Estructural (PyMOL):** Se analizaron ambos modelos en representación *cartoon*, destacando la cadena lateral en formato *sticks* del residuo conservado de triptófano (**W37**) en el sitio de unión y superponiendo la superficie molecular con $50\%$ de transparencia sobre fondo blanco.

---

## Resultados Visuales (PyMOL)

### 1. Modelo por Homología (SWISS-MODEL — Molde `4inx.1.A`)
![Modelo LbotPBP1 SWISS-MODEL](ejercicio1_SwissModel.png)

### 2. Modelo por Inteligencia Artificial (AlphaFold2 — `rank_001`)
![Modelo LbotPBP1 AlphaFold2](ejercicio1_Alphafold.png)
