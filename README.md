# 📱 Análisis de Clientes ConnectaTel

Análisis exploratorio de datos (EDA) del comportamiento de los clientes de **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica, con información registrada hasta el año **2024**.

---

## 🎯 Objetivo del proyecto

Construir un **perfil estadístico de los clientes** a partir de sus datos demográficos y de su uso real de los servicios, con el fin de:

- Evaluar y mejorar la **calidad de los datos** (nulos, valores centinela, fechas imposibles).
- Resumir el **comportamiento de uso** por cliente (mensajes, llamadas y minutos).
- Detectar **comportamientos atípicos** (outliers).
- Crear **segmentos de clientes** por nivel de uso y por edad.
- Traducir los hallazgos en **recomendaciones** para estrategias de retención y mejora de planes.

---

## 🗂️ Datasets utilizados

| Archivo | Descripción | Filas | Columnas principales |
|---|---|---|---|
| `plans.csv` | Planes vigentes (Básico y Premium) | 2 | `plan_name`, `messages_included`, `gb_per_month`, `minutes_included`, `usd_monthly_pay`, `usd_per_gb`, `usd_per_message`, `usd_per_minute` |
| `users_latam.csv` | Información de los clientes | 4,000 | `user_id`, `first_name`, `last_name`, `age`, `city`, `reg_date`, `plan`, `churn_date` |
| `usage.csv` | Detalle del uso de servicios (llamadas y mensajes) | 40,000 | `id`, `user_id`, `type` (`call` / `text`), `date`, `duration` (minutos, solo llamadas), `length` (caracteres, solo mensajes) |

**Relaciones:** `usage.user_id` → `users_latam.user_id` y `users_latam.plan` → `plans.plan_name`.

---

## 🧩 Etapas del análisis

1. **Cargar y explorar:** carga de los tres datasets, vista previa y revisión de estructura (`.shape`, `.info()`).
2. **Calidad de datos:**
   - Conteo y proporción de valores nulos.
   - Detección de valores inválidos (*sentinels*): `age = -999` y `city = "?"`.
   - Revisión de fechas y detección de fechas imposibles (registros con año 2026).
3. **Limpieza básica:**
   - `age`: sentinel reemplazado por la mediana de las edades válidas.
   - `city`: `"?"` convertido a nulo.
   - `reg_date`: fechas futuras marcadas como nulas.
   - Verificación de que los nulos en `duration` y `length` son estructurales (dependen de `type`, es decir, MAR) y se conservan.
4. **Estadísticas de uso por usuario:** agregación de `usage` por `user_id` (`cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`) y unión con `users` mediante `left join`.
5. **Distribuciones y outliers:** histogramas por plan, boxplots y límites por método **IQR**.
6. **Segmentación de clientes:**
   - `grupo_uso`: Bajo uso / Uso medio / Alto uso.
   - `grupo_edad`: Joven / Adulto / Adulto Mayor.
7. **Insight ejecutivo:** conclusiones y recomendaciones para los *stakeholders*.
8. **Entrega:** versionado del notebook y documentación en GitHub.

---

## 🛠️ Tecnologías

- Python 3.9 o superior
- `pandas`
- `numpy`
- `seaborn`
- `matplotlib`

---

## ▶️ Cómo ejecutar el notebook

### Opción A: Google Colab (recomendada)

1. Abre el notebook en Colab:
   👉 **[Abrir en Google Colab](https://colab.research.google.com/drive/1Rk89stQgyX6s0ogqeOtJfGIQ58Igvj1k?usp=sharing)**
2. Sube los tres archivos CSV al entorno de Colab (panel izquierdo → **Archivos** → **Subir**).
3. Si es necesario, ajusta las rutas de carga para que coincidan con la ubicación de los archivos, por ejemplo:
   ```python
   plans = pd.read_csv('/content/plans.csv')
   users = pd.read_csv('/content/users_latam.csv')
   usage = pd.read_csv('/content/usage.csv')
   ```
4. Ejecuta todas las celdas: **Entorno de ejecución → Ejecutar todo**.

### Opción B: Entorno local (Jupyter)

```bash
git clone <URL-de-este-repositorio>
cd <nombre-del-repositorio>
pip install pandas numpy seaborn matplotlib jupyter
jupyter notebook
```

Abre el archivo `.ipynb` y ejecuta las celdas en orden.

---

## 🔁 Guía breve de reproducción

1. Obtén el notebook y los tres CSV (`plans.csv`, `users_latam.csv`, `usage.csv`).
2. Coloca los CSV en la carpeta que usa el notebook (`/datasets/` en el enunciado original) o actualiza las rutas en la celda de carga.
3. Ejecuta las celdas **en orden**, de arriba hacia abajo. Algunas celdas dependen de transformaciones previas (por ejemplo, la limpieza del Paso 3 antes de la agregación del Paso 4).
4. Verifica los resultados clave:

| Verificación | Valor esperado |
|---|---|
| Filas de `users` / `usage` | 4,000 / 40,000 |
| Sentinels `age = -999` | 55 |
| `city` nulos tras limpieza (469 + 96 de `"?"`) | 565 |
| Fechas `reg_date` imposibles (año 2026) | 40 |
| Distribución de planes | Básico 64.9 % · Premium 35.1 % |
| Usuarios por `grupo_uso` | Uso medio 2,943 · Bajo uso 779 · Alto uso 278 |
| Usuarios por `grupo_edad` | Adulto 2,018 · Adulto Mayor 1,222 · Joven 760 |

---

## 📊 Hallazgos principales

- **Calidad de datos:** sentinels en `age` (1.4 %) y `city` (2.4 %), y 40 fechas futuras en `reg_date` (1.0 %).
- **Plan vs. uso:** el consumo mediano es prácticamente igual en Básico y Premium, y casi ningún usuario se acerca a los límites incluidos en su plan.
- **Edad vs. uso:** la distribución de niveles de uso es similar en los tres grupos de edad.
- **Outliers:** los outliers en mensajes y llamadas se concentran en el segmento Alto uso; los de minutos de llamada aparecen sobre todo en Uso medio, porque la segmentación se basa en conteos y no en duración.
- **Recomendación general:** revisar la propuesta de valor del plan Premium y diseñar acciones diferenciadas para los segmentos de Bajo y Alto uso.

> Las conclusiones de este análisis son descriptivas. Las relaciones con *churn* o rentabilidad requerirían pruebas estadísticas y datos de ingresos que este proyecto no incluye.

---

## 📁 Estructura sugerida del repositorio

```
├── README.md
├── notebooks/
│   └── S7_Version-Estudiante-Project-ConnectaTel.ipynb
└── data/
    ├── plans.csv
    ├── users_latam.csv
    └── usage.csv
```

Si usas esta estructura, actualiza las rutas de carga en el notebook (por ejemplo, `../data/plans.csv`).

---

## 👤 Autor

**Nombre:** _tu nombre aquí_
**LinkedIn / GitHub:** _tu enlace aquí_
