# 📡 Análisis de Clientes — ConnectaTel

Proyecto de análisis de datos para evaluar el comportamiento de los clientes de **ConnectaTel**, empresa de telecomunicaciones en Latinoamérica, con datos registrados hasta el año 2024.

---

## 🎯 Objetivo

Explorar, limpiar y analizar los datos de clientes y uso de servicios para:

- Construir un **perfil estadístico** de los clientes
- Detectar **comportamientos atípicos** (outliers)
- Crear **segmentos de clientes** por nivel de uso y edad
- Identificar **patrones de consumo** y oportunidades de negocio
- Diseñar **estrategias de retención** y mejoras en los planes ofrecidos

---

## 📁 Datasets Utilizados

| Archivo | Descripción | Registros |
|---|---|---|
| `plans.csv` | Planes disponibles: precio, minutos incluidos, GB, costo por excedente | Pocos (uno por plan) |
| `users_latam.csv` | Información de clientes: edad, ciudad, fecha de registro, plan, churn | 4,000 |
| `usage.csv` | Detalle de uso real: llamadas (duración) y mensajes (longitud) | 40,000 |

> Los archivos deben estar disponibles en `/datasets/` o en la ruta configurada al inicio del notebook.

---

## 🔬 Etapas del Análisis

### 1. Carga y Exploración
- Carga de los tres datasets con `pd.read_csv()`
- Vista rápida con `.head()`, `.shape` y `.dtypes`
- Revisión de valores nulos por columna y proporción

### 2. Diagnóstico de Calidad de Datos
- Identificación de sentinels: `-999` en `age`, `"?"` en `city`
- Detección de fechas imposibles: año `2026` en `reg_date`
- Clasificación de nulos: estructurales (MNAR), reales e interpretables

### 3. Limpieza de Datos
- Reemplazo de sentinel `-999` por la mediana en `age`
- Reemplazo de `"?"` por `NaN` en `city`
- Marcado como `NaT` de fechas futuras en `reg_date`
- Eliminación de 50 filas sin fecha en `usage`
- Validación de nulos estructurales en `duration` y `length`

### 4. Agregación y Construcción del Perfil de Usuario
- Creación de columnas auxiliares `is_text` e `is_call`
- Agrupación por `user_id`: `cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`
- Merge con `users` para construir `user_profile`

### 5. Visualización de Distribuciones
- Histogramas por plan para `age`, `cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`
- Boxplots para identificación visual de outliers
- Análisis de límites IQR y decisión de tratamiento

### 6. Segmentación de Clientes
- `grupo_uso`: Bajo uso / Uso medio / Alto uso (por llamadas y mensajes)
- `grupo_edad`: Joven / Adulto / Adulto Mayor (por edad)
- Visualización con `countplot` de la distribución por segmento

### 7. Insight Ejecutivo
- Síntesis de hallazgos para stakeholders
- Recomendaciones de negocio: mejoras de planes, nuevos segmentos, estrategias de retención

---

## ▶️ Cómo Ejecutar el Notebook

### Opción A — Google Colab (recomendado)

1. Abre [Google Colab](https://colab.research.google.com/)
2. Ve a **Archivo → Subir notebook** y carga el archivo `.ipynb`
3. Sube los archivos CSV desde **Archivos → Subir**:
   - `plans.csv`
   - `users_latam.csv`
   - `usage.csv`
4. Ajusta las rutas de carga al inicio del notebook:
   ```python
   plans = pd.read_csv('plans.csv')
   users = pd.read_csv('users_latam.csv')
   usage = pd.read_csv('usage.csv')
   ```
5. Ejecuta todas las celdas con **Runtime → Run all**

### Opción B — Jupyter Notebook local

```bash
# Instalar dependencias
pip install pandas seaborn matplotlib

# Lanzar Jupyter
jupyter notebook
```

Abre el archivo `.ipynb` y asegúrate de que los CSV estén en `/datasets/` o ajusta las rutas.

---

## 🔁 Guía de Reproducción

Para reproducir el análisis desde cero en orden:

```
1. Ejecutar celda de imports y carga de datos
2. Ejecutar exploración inicial (head, dtypes, nulos)
3. Aplicar limpieza: sentinels, fechas, nulos
4. Construir usage_agg y user_profile
5. Generar histogramas y boxplots
6. Crear columnas grupo_uso y grupo_edad
7. Visualizar segmentos con countplot
```

> ⚠️ Si el kernel se reinicia, ejecuta nuevamente la celda de inicialización completa que incluye imports, carga de datos y todas las limpiezas. Esto reconstruye `user_profile` en un solo paso.

---

## 🛠️ Librerías Requeridas

| Librería | Uso |
|---|---|
| `pandas` | Manipulación y limpieza de datos |
| `seaborn` | Visualizaciones estadísticas |
| `matplotlib` | Control de figuras y gráficos |

---

## 📄 Outputs del Proyecto

- `insight_ejecutivo_connectatel.docx` — Reporte ejecutivo con hallazgos y recomendaciones para stakeholders
- `README.md` — Este archivo

---

*Datos registrados hasta diciembre 2024 — ConnectaTel Latinoamérica*
