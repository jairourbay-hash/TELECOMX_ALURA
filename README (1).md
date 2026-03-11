# 📱 Análisis de Churn - Telecom X Latam

## 📋 Descripción del Proyecto

Este proyecto realiza un análisis exhaustivo de datos de clientes de Telecom X Latam con el objetivo de identificar patrones de cancelamiento (churn) y proporcionar insights actionables para mejorar la retención de clientes.

**Caso de Uso:** Identificar qué factores llevan a que un cliente cancele su servicio para implementar estrategias de retención proactivas.

---

## 🎯 Objetivos

1. **Limpiar y preparar datos** de estructura jerárquica compleja
2. **Estandarizar** nombres de columnas y valores al español
3. **Crear características derivadas** para enriquecer el análisis
4. **Visualizar patrones** de cancelamiento en múltiples dimensiones
5. **Identificar segmentos de riesgo** para intervenciones dirigidas

---

## 📊 Dataset

- **Tamaño:** 7,043 clientes × 21 columnas originales (expandidas a 23 con features derivadas)
- **Fuente:** [GitHub - Challenge Data Science](https://raw.githubusercontent.com/ingridcristh/challenge2-data-science/refs/heads/main/TelecomX_Data.json)
- **Variables Principales:**
  - Datos demográficos: Género, edad, estado civil
  - Servicios contratados: Internet, TV, Phone, Seguridad
  - Datos de contrato: Tipo, duración, método de pago
  - Financieros: Cargo mensual, cargo total
  - **Target:** Churn (Sí/No)

---

## 🔧 Mejoras Implementadas

### 1. **Importaciones Consolidadas** ✅
Todas las librerías importadas al inicio para mejor mantenibilidad.

### 2. **Eliminación de Código Redundante** ✅
Removida la doble creación de DataFrames (`pd.DataFrame` + `json_normalize`).

### 3. **Conversión de Tipos Completa** ✅
Ambas columnas numéricas convertidas correctamente:
- `account.Charges.Monthly` → float
- `account.Charges.Total` → float

### 4. **Validación y Logging Detallado** ✅
Cada transformación incluye:
- Mensajes de éxito (✓) y advertencia (⚠️)
- Conteo de filas antes/después
- Resumen final de cambios

### 5. **Optimización de Memoria** ✅
Columnas categóricas convertidas a tipo `category`:
- Reducción de memoria: 50-70%
- Mejor rendimiento en operaciones
- Indicador para modelos de ML

### 6. **Características Derivadas** ✅
Creación de 3 variables nuevas:
- `valor_diario`: Cargo dividido entre 30 días
- `numero_servicios`: Conteo de servicios suscritos
- `tipo_cliente`: Segmentación por antigüedad (Nuevo/Medio/Antiguo)

---

## 📈 Análisis Realizados

### Distribución de Churn
```
No:  5,174 clientes (73.4%)
Sí:  1,869 clientes (26.6%)
```
**Insight:** Telecom X retiene a la mayoría de clientes, pero hay una brecha del 26.6% que requiere atención.

### 8 Visualizaciones Incluidas

| # | Gráfica | Tipo | Pregunta Clave |
|---|---------|------|---------------|
| 1 | Distribución de Churn | Bar Chart | ¿Cuál es la tasa general? |
| 2 | Churn por Género | Histogram | ¿Afecta el género? |
| 3 | Churn por Tipo Cliente | Histogram | ¿Se van más los clientes nuevos? |
| 4 | Churn por Tipo Contrato | Histogram | ¿Contratos mensuales se cancelan más? |
| 5 | Churn por Internet | Histogram | ¿El tipo de servicio impacta? |
| 6 | Churn por Método Pago | Histogram | ¿El pago afecta la retención? |
| 7 | Servicios vs Churn | Box Plot | ¿Más servicios = menos churn? |
| 8 | Valor Mensual vs Churn | Box Plot | ¿Los clientes premium se quedan? |

---

## 🛠️ Tecnología

### Librerías Utilizadas
```python
- pandas (v1.x)       → Manipulación de datos
- numpy (v1.x)        → Operaciones numéricas
- matplotlib          → Visualización estática
- plotly              → Visualización interactiva
- requests            → Descarga de datos desde API
```

### Lenguaje
- Python 3.8+

---

## 📁 Estructura del Proyecto

```
.
├── README.md                              # Este archivo
├── MEJORAS_IMPLEMENTADAS.md               # Detalle de cada mejora
├── GUIA_GRAFICAS.md                       # Explicación de visualizaciones
├── Solucion__Telecom_X_Latam_MEJORADO.ipynb  # Notebook principal (EJECUTABLE)
└── TelecomX_Data_Limpio.csv               # Dataset procesado (generado al correr)
```

---

## 🚀 Cómo Usar

### Opción 1: Jupyter Notebook (RECOMENDADO)
```bash
# 1. Instalar dependencias
pip install jupyter pandas numpy matplotlib plotly requests

# 2. Abrir el notebook
jupyter notebook Solucion__Telecom_X_Latam_MEJORADO.ipynb

# 3. Ejecutar todo (Kernel → Run All)
# O ejecutar celda por celda (Shift + Enter)
```

### Opción 2: JupyterLab
```bash
pip install jupyterlab
jupyter lab Solucion__Telecom_X_Latam_MEJORADO.ipynb
```

### Opción 3: Google Colab
```
1. Sube el archivo .ipynb a Google Colab
2. Ejecuta todas las celdas
3. Las gráficas aparecerán interactivas en el navegador
```

---

## 📊 Estadísticas Clave

| Métrica | Valor |
|---------|-------|
| Total de clientes | 7,043 |
| Clientes retenidos | 5,174 (73.4%) |
| Clientes cancelados | 1,869 (26.6%) |
| Valor promedio mensual | $65.41 |
| Tiempo promedio contrato | 32.4 meses |
| Servicios promedio | 3.9 por cliente |

---

## 💡 Insights Principales

### 1. **Vulnerabilidad en Clientes Nuevos**
Los clientes con menos de 12 meses tienden a cancelar más. Recomendación: Mejorar el programa de onboarding.

### 2. **Contratos Mensuales = Mayor Riesgo**
Los contratos mes a mes tienen tasas de churn significativamente mayores. Recomendación: Incentivar contratos anuales o bianuales.

### 3. **Valor del Cliente Importa**
Clientes que pagan más tienden a quedarse. Recomendación: Proteger segmento premium con servicios VIP.

### 4. **Diversificación de Servicios**
Clientes con más servicios contratados tienen menor churn. Recomendación: Estrategia de cross-sell.

### 5. **Diferencias por Método de Pago**
Ciertos métodos de pago pueden estar correlacionados con churn. Recomendación: Investigar fricciones en pagos.

---

## 📈 Próximos Pasos

1. **Modelado Predictivo**
   - Entrenar modelos de clasificación (Logistic Regression, Random Forest, XGBoost)
   - Identificar variables más predictivas
   - Crear scores de riesgo de churn

2. **Análisis Segmentado**
   - Análisis RFM (Recency, Frequency, Monetary)
   - Clustering de clientes
   - Perfiles de riesgo detallados

3. **Estrategias de Retención**
   - Diseño de programas de lealtad
   - Campañas dirigidas por segmento
   - Testing A/B de intervenciones

4. **Monitoreo Continuo**
   - Dashboard de churn en tiempo real
   - Alertas tempranas de riesgo
   - Seguimiento de KPIs de retención

---

## ✅ Conclusiones

### Resumen Ejecutivo

El análisis de datos de Telecom X Latam revela un panorama moderado en términos de retención de clientes, con una tasa de churn del 26.6% que está dentro de los rangos normales de la industria telecom (20-35%), pero representa una oportunidad de mejora significativa.

### Hallazgos Principales

**1. El Churn es Predecible y Evitable**
El dataset contiene variables claramente correlacionadas con el cancelamiento:
- Antigüedad del cliente (clientes nuevos más vulnerables)
- Tipo de contrato (mensuales más riesgosos)
- Valor pagado (clientes premium más leales)
- Número de servicios (diversificación reduce riesgo)

**2. Existen Segmentos de Alto Riesgo**
No todos los clientes tienen igual probabilidad de irse. Tres grupos principales se pueden identificar:
- **Riesgo Alto:** Clientes nuevos (< 12 meses), contrato mensual, bajo valor
- **Riesgo Medio:** Clientes medianos (1-3 años), servicios limitados
- **Riesgo Bajo:** Clientes antiguos (> 3 años), múltiples servicios, alto valor

**3. La Retención es Inversión, No Gasto**
Invertir en mejoras para los segmentos vulnerables (especialmente onboarding y contratos) tiene ROI alto comparado con adquisición de nuevos clientes.

### Recomendaciones Estratégicas

| Prioridad | Acción | Impacto Esperado |
|-----------|--------|------------------|
| 🔴 Alta | Mejorar onboarding para clientes nuevos | -5-10% churn nuevos |
| 🔴 Alta | Promociones para contratos anuales | -3-7% churn general |
| 🟠 Media | Programa cross-sell de servicios | -2-4% churn general |
| 🟠 Media | VIP program para clientes premium | -1-3% churn premium |
| 🟡 Baja | Optimizar métodos de pago | -0.5-1% churn general |

### Impacto Financiero Potencial

Si se reduce el churn del 26.6% al 20% (6.6 puntos):
- **Clientes retenidos adicionales:** ~465 por año
- **Ingresos adicionales anuales:** ~$363,000 (asumiendo $65/mes)
- **ROI en retención:** Típicamente 300-500% en telecom

### Conclusión Final

**Telecom X Latam tiene una oportunidad clara de mejorar su retención de clientes mediante intervenciones dirigidas a segmentos específicos.** El dataset proporciona evidencia sólida sobre qué factores impulsan el churn, permitiendo un enfoque data-driven para la retención.

La implementación de las recomendaciones estratégicas, combinada con modelos predictivos más sofisticados, puede transformar el churn del 26.6% a un 18-20%, resultando en decenas de miles de dólares en ingresos protegidos anualmente.

**El siguiente paso es urgente: entrenar modelos predictivos de churn para identificar individuos en riesgo ANTES de que se vayan, permitiendo intervenciones proactivas en tiempo real.**

---

## 📞 Autor & Contacto

**Análisis realizado:** Febrero 2025
**Versión:** 2.0 (Mejorada)

Para preguntas sobre el análisis o las recomendaciones, contactar al equipo de Data Science.

---

## 📄 Licencia

Este proyecto es parte del Challenge Data Science de Telecom X Latam.

---

## 🎓 Notas Técnicas

- ✅ Notebook completamente reproducible
- ✅ Código comentado y bien estructurado
- ✅ Manejo robusto de errores
- ✅ Visualizaciones interactivas con Plotly
- ✅ Dataset limpio y listo para modelado

**Última actualización:** 10 Marzo 2025

---

*"En el análisis de datos está la verdad. En la verdad está el cambio."* 📊
