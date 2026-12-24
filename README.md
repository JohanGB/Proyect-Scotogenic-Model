# Modelo escotogénico: neutrinos y materia oscura

**Español** · [English](README.en.md) · [Resumen en el portafolio](https://johangb.github.io/#investigacion)

[![La historia del proyecto: qué es, cómo funciona y a qué se llegó](docs/historia.png)](https://johangb.github.io/#investigacion)

Tesis de pregrado en Física (Universidad de los Andes). Estudia la fenomenología de materia
oscura del modelo escotogénico, que explica la masa de los neutrinos a un lazo y ofrece
candidatos a materia oscura estables por una simetría Z₂.

![Densidad reliquia de los tres candidatos frente a su masa (barrido MCMC)](Results/Images/Omega_h2-M_DM_color_MCMC.png)

## Preguntas

- ¿Cuál es la densidad reliquia en el escenario de *freeze-out*?
- ¿Cómo se correlaciona con los demás parámetros del modelo?
- ¿Cuál de los tres candidatos a materia oscura es viable y qué procesos dominan su densidad reliquia?

## Qué se hizo

- Un flujo automatizado en Python que conecta tres programas científicos:
  **SARAH** (modelo y reglas de Feynman) → **SPheno** (espectro de masas) → **micrOMEGAs**
  (densidad reliquia y detección directa).
- Exploración de **13 variables** del modelo, con **22.000 escenarios válidos**.
- Barridos con **caminata aleatoria** y **MCMC**, comparados entre sí.
- Comparación de los tres candidatos con la densidad observada,
  **Ωh² = 0,1199 ± 0,0012**, y con los límites de detección directa del experimento **LZ**
  y de violación de sabor leptónico de **MEG** (μ → eγ) y μ → 3e.

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `Tools/SARAH` | Definición del modelo (`ScotoMod.m`, partículas, parámetros) |
| `Tools/SPheno` | Configuración y versión de SPheno usada |
| `Tools/micrOMEGAs` | Salidas de micrOMEGAs y scripts de secciones eficaces |
| `Tools/FeynRules`, `Tools/MadGraph` | Modelo UFO para generar procesos |
| `Tools/Python` | Lectura de las cadenas `.root`, listas y comparación con datos de LZ |
| `Results/Images` | Gráficas de los barridos (densidad reliquia, masas, acoples, LFV) |
| `Results/Scan's Files` | Cadenas de los barridos en formato ROOT |
| `run_sarah_Scotogenic.nb` | Notebook de Mathematica que corre SARAH |
| `Scotogenic-EWSB.pdf` | Documento generado por SARAH con las ecuaciones del modelo |

## Créditos y código de terceros

Este repositorio reúne trabajo propio de la tesis con código y programas de otras personas. Lo que
consta en los archivos:

| Archivo o carpeta | Autoría o procedencia |
| --- | --- |
| `Tools/SARAH/ScotoMod.m` | V. De Romeri, J. Nava, M. Puerta, A. Vicente, G. Ardila, A. Florez y O. Zapata; primera implementación de G. Ardila (7-jul-2023) |
| `Tools/MadGraph/parser.py` | Cristian Rodríguez, Andrés Florez, Oscar Zapata y Gustavo Ardila; usa [xSLHA](https://github.com/fstaub/xSLHA), de Florian Staub |
| `Tools/MadGraph/Cross_Sections_Scalars.py`, `Plots_paper_Scalars.py` | Sin autor indicado en el archivo; dependen de `parser.py` y de rutas de otro usuario del grupo |
| `Tools/FeynRules/ScotoMod` | Modelo de FeynRules basado en el del doblete inerte; `GaugeGroup.fr` y `SMParts.fr` se conservan sin cambios |
| `Tools/FeynRules/ScotoMod/*/ScotoMod_UFO` | Generado por FeynRules; incluye archivos de Claude Duhr y Olivier Mattelaer |
| `Tools/SPheno/SPheno-4.0.5.zip` | Copia de SPheno, de sus autores |
| `Tools/micrOMEGAs` | Plantillas y archivos de micrOMEGAs y CalcHEP, de sus autores, adaptados al modelo |
| `Tools/Python/LZ.csv` | Límites de detección directa del experimento LZ |

**Licencia:** el repositorio no tiene una licencia general, porque incluye código de terceros. Para
reutilizar un archivo, consulta a sus autores o la licencia del programa del que procede.

## Limitaciones

- Es un repositorio de investigación académica: guarda los insumos y resultados del trabajo,
  no un paquete instalable. Reproducirlo exige instalar Mathematica, SARAH, SPheno y micrOMEGAs.
- El archivo del barrido aleatorio completo está en el almacenamiento de la universidad
  (ver `Results/Scan's Files/README.md`).
