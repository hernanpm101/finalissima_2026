# ⚽ Finalissima 2026 – Análisis Predictivo Argentina 🇦🇷 vs España 🇪🇸

Este repositorio contiene la comparación técnica y estadística de **tres modelos de predicción** aplicados al partido entre Argentina y España (Finalissima 2026).

El objetivo es evaluar rigurosamente cuál enfoque es más sólido desde el punto de vista metodológico, evitando errores como *data leakage* y mejorando la calibración probabilística.

---

## 📚 Fuentes de Datos

- Datos históricos internacionales derivados de registros oficiales de la FIFA  
- Competiciones organizadas por UEFA  
- Competiciones organizadas por CONMEBOL  
- Dataset público: International Football Results (2000–2025)

---

# 🧠 Modelos Implementados

---

## 1️⃣ Modelo ChatGPT (Versión Inicial)

### 🔹 Enfoque
- Distribución de Poisson para modelar goles.
- Simulación Monte Carlo (10.000 iteraciones).
- XGBoost para clasificación de victoria.

### 🔹 Problema Detectado
El modelo XGBoost utilizaba:
- `home_score`
- `away_score`
- `goal_diff`
- `total_goals`

para predecir el resultado del mismo partido.

Esto genera **data leakage crítico**.

### 🔹 Conclusión
Modelo inválido desde el punto de vista científico.  
Se incluye como ejemplo pedagógico de error común en Machine Learning.

---

## 2️⃣ Modelo Gemini

### 🔹 Enfoque
- Poisson simple basado en promedio reciente de goles.
- Simulación Monte Carlo (20.000 iteraciones).
- Uso de forma reciente (últimos partidos).

### 🔹 Fortalezas
✔ Implementación correcta de Poisson  
✔ Evita leakage explícito  
✔ Código limpio y reproducible  

### 🔹 Limitaciones
- No modela defensa relativa.
- No pondera por tipo de competencia.
- No incluye validación fuera de muestra.
- No incorpora ranking FIFA.

### 🔹 Nivel Técnico
Intermedio.

---

## 3️⃣ Modelo DeepSeek (Avanzado)

### 🔹 Enfoque
- Modelo Poisson estructurado (ataque / defensa relativos).
- Simulación Monte Carlo (50.000 iteraciones).
- Feature engineering basado en forma reciente.
- XGBoost con división temporal.
- Evaluación con:
  - Accuracy
  - Brier Score
- Ensamble ponderado.
- Intervalos de confianza.

### 🔹 Fortalezas
✔ Estructura tipo Dixon-Coles simplificada  
✔ Validación temporal (evita leakage)  
✔ Métrica adecuada para probabilidades (Brier)  
✔ Ensamble estadístico + ML  
✔ Visualizaciones profesionales  

### 🔹 Limitaciones
- No pondera importancia del torneo.
- No incorpora ranking FIFA dinámico real.
- Pesos del ensamble no optimizados formalmente.

### 🔹 Nivel Técnico
Alto – el modelo más sólido de los tres.

---

# 📊 Comparación Metodológica

| Criterio | ChatGPT | Gemini | DeepSeek |
|----------|----------|----------|-----------|
| Poisson estructurado | ❌ | ❌ | ✔ |
| Monte Carlo | ✔ | ✔ | ✔ |
| Validación temporal | ❌ | ❌ | ✔ |
| Data Leakage | ❌ Crítico | ✔ | ✔ |
| Ensamble | Básico | ❌ | ✔ |
| Métrica Brier | ❌ | ❌ | ✔ |

---

# 🚀 Versión Profesional Recomendada

La versión ideal combina lo mejor del modelo DeepSeek con mejoras adicionales:

### ✔ Incorporar ranking oficial FIFA dinámico  
### ✔ Ponderar partidos según competencia:
- Mundial
- Eliminatorias UEFA / CONMEBOL
- Copa América / Euro
- Amistosos

### ✔ Optimizar pesos del ensamble mediante minimización del Brier Score  
### ✔ Implementar validación cruzada temporal  
### ✔ Calibración probabilística (Platt Scaling o Isotonic Regression)

---

# 📉 Formulación Matemática

Modelo de goles:


- A = fuerza ofensiva  
- D = fuerza defensiva rival  
- R = ranking FIFA  

---

# 🎯 Conclusiones

- El fútbol es altamente estocástico.
- Pequeños errores metodológicos (como leakage) invalidan modelos.
- La validación temporal es clave en datos deportivos.
- El ensamble mejora estabilidad probabilística.
- Un modelo bien construido reduce incertidumbre, pero no elimina la imprevisibilidad del deporte.

---

# 🛠 Tecnologías Utilizadas

- Python
- Pandas
- NumPy
- XGBoost
- Scikit-Learn
- SciPy
- Matplotlib

---

# 📌 Autor

**Hernán Pérez**  
Data Science | Machine Learning | Sports Analytics  

---

Si deseas contribuir o proponer mejoras metodológicas, los pull requests son bienvenidos.
