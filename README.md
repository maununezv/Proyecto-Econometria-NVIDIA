# Rendimientos de NVIDIA, el Nasdaq-100 y el SOX: asociación y efectos de la multicolinealidad

Proyecto final de **Fundamentos de Econometría**, Universidad Panamericana.
Profesor: Julio César Galindo López. Entrega: 23 de noviembre de 2026.

**Integrantes**
- Santiago Hernández Santos
- Annuar Espinosa Abouchard
- José Mauricio Núñez Valencia

## Pregunta de investigación

¿En qué medida los rendimientos semanales de NVIDIA se asocian con los del Nasdaq-100 y el índice de semiconductores SOX, y cómo afecta la multicolinealidad a la precisión e interpretación de los coeficientes?

**Hipótesis**
- H1: relación positiva con el Nasdaq-100.
- H2: relación positiva con el SOX.
- H3: con los dos índices en el mismo modelo, cada coeficiente es menor y menos preciso.

![Precios normalizados](resultados/figuras/01_precios_historicos.png)

## Datos y modelos

Precios de cierre ajustados de NVDA, ^NDX y ^SOX de Yahoo Finance (1 nov 2021 a 30 oct 2026), convertidos a 260 rendimientos logarítmicos semanales en %. Se estiman tres modelos por MCO:

| Modelo | Especificación |
|---|---|
| M1 | r_NVDA = β₀ + β₁·r_NASDAQ + u |
| M2 | r_NVDA = β₀ + β₂·r_SOX + u |
| M3 | r_NVDA = β₀ + β₁·r_NASDAQ + β₂·r_SOX + u |

## Resultados principales

| Variable | M1 | M2 | M3 |
|---|---|---|---|
| r_NASDAQ | 1.699*** (0.084) | | 0.876*** (0.165) |
| r_SOX | | 1.050*** (0.051) | 0.577*** (0.101) |
| R² | 0.614 | 0.620 | 0.657 |

Errores estándar entre paréntesis. *** p < 0.001. n = 260.

- Se confirman H1 y H2: NVIDIA se mueve más que ambos índices (pendientes mayores a uno en los modelos simples).
- Se confirma H3: la correlación entre índices es 0.877 y el VIF es 4.33. Al incluir los dos, los errores estándar casi se duplican y cada pendiente baja a la mitad.
- El efecto conjunto (suma de coeficientes = 1.45) se estima con precisión, pero no se puede rechazar que los dos coeficientes sean iguales (p = 0.247): los datos no alcanzan para saber cuál índice pesa más.
- Con errores HC3 y Newey-West los coeficientes siguen con p < 0.001.
- NVIDIA forma parte de los dos índices, así que se trata de relaciones entre variables, no de causa y efecto.

## Contenido del repositorio

| Carpeta | Contenido |
|---|---|
| `codigo/` | Scripts de Python numerados en el orden en que se corren |
| `datos/raw/` | Precios diarios originales descargados de Yahoo Finance |
| `datos/processed/` | Base de rendimientos semanales usada en las regresiones |
| `datos/diccionario_datos.csv` | Descripción de cada variable |
| `documentos/` | Informe final en PDF y presentación |
| `resultados/tablas/` | Estadísticos descriptivos, matriz de correlación, VIF y comparación de modelos |
| `resultados/figuras/` | Gráficas del informe y diagnósticos de residuos |

**Scripts**

| Script | Qué hace |
|---|---|
| `00_verificar_entorno.py` | Revisa que las librerías estén instaladas |
| `01_descarga_limpieza.py` | Descarga precios y calcula rendimientos semanales |
| `02_descriptivos.py` | Tabla 1, matriz de correlación y figuras descriptivas |
| `03_regresiones_mco.py` | Modelos M1, M2 y M3 (Tablas 2 y 3) |
| `04_multicolinealidad.py` | VIF (Tabla 4) |
| `05_diagnosticos.py` | Pruebas de Breusch-Pagan, Durbin-Watson, Breusch-Godfrey y Jarque-Bera (Tabla 5) |
| `06_graficas_diagnostico.py` | Gráficas de residuos (Figuras 2 y 3) |

## Cómo reproducir el análisis

Requiere Python 3.13 (o 3.10+).

```bash
git clone https://github.com/maununezv/Proyecto-Econometria-NVIDIA.git
cd Proyecto-Econometria-NVIDIA
pip install -r requirements.txt

python codigo/00_verificar_entorno.py
python codigo/01_descarga_limpieza.py   # opcional: vuelve a descargar los datos
python codigo/02_descriptivos.py
python codigo/03_regresiones_mco.py
python codigo/04_multicolinealidad.py
python codigo/05_diagnosticos.py
python codigo/06_graficas_diagnostico.py
```

El script 01 descarga los datos otra vez desde Yahoo Finance; los precios ajustados pueden cambiar un poco con el tiempo. Para obtener exactamente los resultados del informe, sáltalo y usa los CSV que ya vienen en `datos/`.

## Referencias principales

- Gujarati, D. N., y Porter, D. C. (2010). *Econometría* (5.ª ed.). McGraw-Hill.
- Wooldridge, J. M. (2020). *Introductory econometrics: A modern approach* (7.ª ed.). Cengage Learning.
- Yahoo Finance. (2026). Datos históricos de NVDA, ^NDX y ^SOX.

La lista completa está en el informe (`documentos/informe_proyecto_final_econometria.pdf`).
