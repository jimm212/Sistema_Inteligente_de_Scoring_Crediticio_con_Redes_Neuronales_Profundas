# 💳 Sistema Inteligente de Scoring Crediticio con Redes Neuronales Profundas

## 🧩 Descripción General

Proyecto de *Machine Learning Ético* orientado al desarrollo de un sistema de **scoring crediticio inteligente**, capaz de predecir la probabilidad de impago de clientes bancarios utilizando redes neuronales profundas.

El objetivo es diseñar un modelo **preciso, interpretable y socialmente responsable**, integrando técnicas modernas de aprendizaje profundo y métodos de explicabilidad (SHAP y LIME).

---

## 🎯 Objetivo del Proyecto

Desarrollar un modelo de **Deep Neural Network (DNN)** que estime la probabilidad de impago de clientes bancarios, priorizando:
- Precisión predictiva.  
- Transparencia y explicabilidad.  
- Mitigación de sesgos y riesgos éticos.

---

## 🧱 Estructura del Proyecto

├── data   
├── notebooks/  
│ └── credit_scoring_analysis.ipynb  
├── requirements.txt  
└── README.md  


---

## ⚙️ Fases del Proyecto

### 1. **Análisis y Preparación de Datos**
- Dataset: *German Credit Data (UCI / Kaggle)*  
- Limpieza, normalización y análisis de distribución de clases.  
- Codificación de variables categóricas.  
- Manejo de desbalanceo con **SMOTE** y **ponderación de clases**.

### 2. **Modelado**
- **DNN base:** arquitectura secuencial con capas densas, Dropout y regularización L2.  
- **ResNet Tabular:** modelo con *skip connections* para mejorar el flujo de gradientes.  
- Entrenamiento con *EarlyStopping* y *ReduceLROnPlateau*.

### 3. **Evaluación y Métricas**
- Métricas: *Accuracy*, *Precision*, *Recall*, *F1-score* y *ROC-AUC*.  
- Análisis de errores tipo I y II y su impacto en contexto financiero.

### 4. **Explicabilidad**
- Interpretación de predicciones con:
  - **SHAP:** valores de contribución global y local.  
  - **LIME:** análisis individual de casos específicos.  

### 5. **Reflexión Ética**
- Identificación de sesgos potenciales (género, edad, ocupación).  
- Estrategias de mitigación.  
- Evaluación de la capacidad explicativa del modelo frente a equipos no técnicos.

---

## 🧰 Tecnologías Utilizadas

| Categoría | Herramientas |
|------------|--------------|
| Lenguaje | Python 3.10+ |
| Frameworks | TensorFlow / Keras|
| NLP y Explicabilidad | SHAP, LIME |
| Manipulación de datos | Pandas, NumPy, Scikit-learn |
| Visualización | Matplotlib, Seaborn |
| Ética y análisis | Jupyter Notebook |

---

## 📊 Resultados Esperados

- AUC-ROC > 0.80 
- Modelo interpretado mediante gráficos SHAP y LIME.  
- Informe sobre impacto ético y mitigación de sesgos.

---

## 🧠 Reflexión Final

> Un modelo solo es útil si es **comprensible**.  
> Este proyecto busca equilibrar **rendimiento técnico** y **responsabilidad social**, demostrando cómo la IA puede apoyar decisiones financieras de manera justa y transparente.

---

## 🧑‍💻 Autor
**Javier Ignacio Medina Muñoz**  
📍 Enfoque: IA Ética, Aprendizaje Profundo y Control Inteligente  
🔗 [LinkedIn](https://www.linkedin.com/in/javier-ignacio-medina-mu%C3%B1oz) | [GitHub](https://github.com/jimm212)
