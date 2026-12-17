# Docking Molecular: Receptor *BmorOR17* con Bombykol y Bombykal

## 1. ¿Qué se estudió?
Se realizó un análisis de **docking molecular** para evaluar la interacción estructural y la afinidad de unión entre el receptor olfativo ***BmorOR17*** (modelo estructural *rank_001*) y dos feromonas de *Bombyx mori*: **Bombykol** y **Bombykal**. Las simulaciones se ejecutaron con **AutoDock Vina**, preparando previamente el receptor y los ligandos en **AutoDockTools v1.5.7**.

## 2. ¿Qué hace el receptor?
***BmorOR17*** es un **receptor olfativo (OR)** de *Bombyx mori* (polilla de la seda) encargado de detectar compuestos químicos volátiles, en particular feromonas sexuales. Al unirse el ligando en su bolsillo hidrofóbico, el receptor contribuye a la transducción de la señal olfativa que regula comportamientos esenciales de comunicación y reproducción del insecto.

## 3. Metodología y parámetros del docking
* **Preparación de estructuras:** AutoDockTools v1.5.7 (conversión a formato `.pdbqt`, adición de hidrógenos polares al receptor y definición de torsiones en los ligandos).
* **Motor de docking:** AutoDock Vina (`exhaustiveness = 8`), ejecutado en Ubuntu (WSL).
* **Visualización estructural:** PyMOL.
* **Sitio de unión (*Pocket 2*):** Residuos `TYR24`, `GLY27` y `LEU28`.
* **Parámetros del Grid Box:**
  * Centro (`center_x`, `center_y`, `center_z`): `-2.072`, `1.143`, `-0.003` Å
  * Tamaño (`size_x`, `size_y`, `size_z`): `24 × 24 × 24` Å (`spacing = 1.000`)

## 4. Resultados y tabla de afinidades (kcal/mol)

### Resumen comparativo (Mejor modo de unión)
| Ligando | Mejor afinidad (Modo 1) | Rango (Modos 1–9) | Diferencia vs. Bombykol |
| :--- | :---: | :---: | :---: |
| **Bombykol** | **-5.094 kcal/mol** | -5.094 a 27.58 kcal/mol | Referencia |
| **Bombykal** | **-4.752 kcal/mol** | -4.752 a -3.44 kcal/mol | +0.342 kcal/mol |

### Detalle de los 9 modos evaluados por AutoDock Vina
| Modo | Bombykol (kcal/mol) | RMSD l.b. / u.b. | Bombykal (kcal/mol) | RMSD l.b. / u.b. |
| :---: | :---: | :---: | :---: | :---: |
| **1** | **-5.094** | 0.000 / 0.000 | **-4.752** | 0.000 / 0.000 |
| 2 | -4.054 | 12.98 / 15.39 | -4.372 | 23.42 / 24.90 |
| 3 | -4.014 | 22.36 / 24.10 | -4.358 | 22.56 / 24.49 |
| 4 | -3.551 | 22.54 / 24.42 | -3.975 | 22.72 / 24.49 |
| 5 | -3.546 | 23.35 / 25.54 | -3.862 | 23.14 / 25.90 |
| 6 | -3.414 | 23.19 / 25.85 | -3.833 | 24.95 / 26.25 |
| 7 | -3.348 | 12.81 / 15.16 | -3.627 | 23.94 / 26.04 |
| 8 | -2.512 | 23.91 / 26.56 | -3.519 | 24.81 / 25.83 |
| 9 | 27.58 | 1.483 / 2.189 | -3.440 | 24.89 / 26.21 |

## 5. ¿Qué se encontró? (Interpretación)
* **Mayor afinidad por Bombykol:** En el mejor modo de unión (Modo 1), **Bombykol** presentó una energía libre de unión más negativa (**-5.094 kcal/mol**) que **Bombykal** (**-4.752 kcal/mol**), con una diferencia de **0.342 kcal/mol**, lo que indica una interacción predicha ligeramente más favorable para Bombykol en el *Pocket 2* de *BmorOR17*.
* **Consistencia energética:** Los valores entre **-4.7 y -5.1 kcal/mol** son coherentes con ligandos alifáticos e hidrofóbicos de tamaño pequeño como las feromonas de lepidópteros.
* **Comportamiento de los modos:** En **Bombykal**, los 9 modos generados fueron energéticamente favorables (todos negativos), mientras que en **Bombykol** el modo 9 mostró una pose de choque estérico/repulsión (**27.58 kcal/mol**), por lo que se descarta y se considera únicamente el **Modo 1** como la conformación representativa.

## 6. Visualización del complejo en PyMOL
En la siguiente figura se observa el acoplamiento del receptor *BmorOR17* junto a las conformaciones predichas de las feromonas dentro del bolsillo de unión (*Pocket 2*):

![Complejo BmorOR17 con Bombykol y Bombykal en PyMOL](complejo_BmorOR17_pymol.png)

## 7. Archivos incluidos en esta carpeta
* `BmorOR17.pdb` / `BmorOR17.pdbqt` — Estructura del receptor y archivo preparado para docking.
* `bombykol.pdb` / `bombykol.pdbqt` / `bombykol_out.pdbqt` — Ligando Bombykol y poses de salida.
* `bombykal.pdb` / `bombykal.pdbqt` / `bombykal_out.pdbqt` — Ligando Bombykal y poses de salida.
* `config.txt` — Parámetros de configuración usados en AutoDock Vina.
* `complejo_BmorOR17_pymol.png` — Render final del complejo obtenido en PyMOL.
* `README.md` — Reporte y documentación del análisis.
## 8. Registro del proceso (Taller 3 Bioinformática)

A continuación se documentan los pasos previos realizados para la identificación del sitio de unión (*Pocket 2*) y la selección de los ligandos:

### 1. Estructura inicial de *BmorOR17* en CASTpFold
Se obtuvo el modelo estructural de la molécula y se analizaron las cavidades disponibles para definir el sitio de docking.

![Estructura inicial BmorOR17 en CASTpFold](Taller%203%20bioinformatica/CASTpFold_j_6b22a5552a276_Screenshot.png)

### 2. Selección de residuos en el Bolsillo 2 (*Pocket 2*)
Se visualizaron y seleccionaron los tres aminoácidos clave en el bolsillo 2 (`TYR24`, `GLY27` y `LEU28`) debido a su ubicación accesible dentro de la cavidad de unión y sus características químicas/hidrofóbicas favorables para interactuar con feromonas de cadena larga.

![Bolsillo 2 - Vista 1](Taller%203%20bioinformatica/CASTpFold_j_6b22a5552a276_Screenshot%20(4).png)

![Bolsillo 2 - Vista 2](Taller%203%20bioinformatica/CASTpFold_j_6b22a5552a276_Screenshot%20(5).png)

![Bolsillo 2 - Vista 3](Taller%203%20bioinformatica/CASTpFold_j_6b22a5552a276_Screenshot%20(6).png)

### 3. Ligandos evaluados (estructuras 3D)
Se descargaron las conformaciones 3D de ambas feromonas para su posterior preparación en formato `.pdbqt`:

* **Bombykol (CID 445128):**
![Bombykol 3D](Taller%203%20bioinformatica/Bombykol_Conformer3D_medium.png)

* **Bombykal (10E-12Z-10-12-Hexadecadienal, CID 10922550):**
![Bombykal 3D](Taller%203%20bioinformatica/10E-12Z-10-12-Hexadecadienal_Conformer3D_medium.png)