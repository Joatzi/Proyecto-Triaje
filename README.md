# Sistema Inteligente Híbrido de Triaje Clínico

Proyecto Integrador · Unidad 4: Aprendizaje Automático y Profundo (nov – dic 2026)

**Integrantes:** Joatzi Analy Lopez Garcia · Jose Mnauel Ortiz Mundo

Prototipo de apoyo hospitalario que combina razonamiento simbólico (reglas IF-THEN en JSON), aprendizaje supervisado, no supervisado, por refuerzo y aprendizaje profundo (CNN).

## Estructura del repositorio

```
proyecto-triaje/
├── README.md
├── requirements.txt
├── reglas_experto.json                  # Base de conocimiento (8 reglas con confianza)
├── Proyecto_Integrador_Hibrido.ipynb    # Notebook con los 4 módulos (un sprint por sección)
├── data/
│   └── dataset.csv                      # Dataset clínico de clase (300 pacientes)
├── figuras/                             # Se generan al ejecutar el notebook
│   ├── matrices_confusion.png
│   ├── codo.png
│   ├── kmeans_pca.png
│   ├── som.png
│   ├── qlearning.png
│   ├── cnn_curvas.png
│   └── cnn_matriz.png
└── informe/
    └── Informe_Tecnico.pdf
```

## Cómo ejecutarlo

### Opción A: Google Colab (recomendada)

1. Abre `Proyecto_Integrador_Hibrido.ipynb` en Colab.
2. Sube `dataset.csv` al panel de archivos (icono de carpeta). El notebook busca cualquier archivo `dataset*.csv`.
3. Activa GPU para la CNN: **Entorno de ejecución → Cambiar tipo de entorno → T4 GPU**.
4. Ejecuta **Entorno de ejecución → Reiniciar y ejecutar todo**. Tarda unos 5 a 6 minutos, casi todo en la CNN.

### Opción B: Local

```bash
python -m venv venv
source venv/bin/activate        # En Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook Proyecto_Integrador_Hibrido.ipynb
```

Coloca `dataset.csv` en la misma carpeta que el notebook y ajusta la ruta de carga si es necesario. La primera ejecución del Módulo 4 descarga PneumoniaMNIST automáticamente (requiere internet).

Todos los resultados son reproducibles: se usa `SEED = 42`.

## Módulos

| Módulo | Contenido | Técnicas |
|---|---|---|
| 1 | Motor de conocimiento experto | 8 reglas IF-THEN en JSON, confianza en [0, 1], motor de inferencia con `operator` (sin `eval`) |
| 2 | Aprendizaje supervisado | KNN, SVM y MLP con `Pipeline` + `GridSearchCV`, matriz de confusión, Accuracy, Precision, Recall, F1, fusión híbrida ML + reglas |
| 3 | No supervisado y refuerzo | K-Means (codo y silhouette), SOM (MiniSom), MDP de triaje con Q-Learning |
| 4 | Aprendizaje profundo | CNN propia (Conv2D + MaxPooling2D) sobre PneumoniaMNIST, integración tabular + reglas + imagen + política Q |

Variables del dataset (nombres exactos): `fiebre`, `edad`, `presion_sistolica`, `presion_diastolica`, `bmi`, `glucosa`, `tos_seca`. Etiqueta: `target`.

## Fusión híbrida

```
p_final  = 0.6 · P(ML) + 0.4 · confianza_reglas
p_global = 0.7 · p_final + 0.3 · P(CNN)
```

Los pesos son una decisión de diseño justificada en el informe.

## Resultados principales

Completar con los valores de la ejecución final:

- Mejor modelo supervisado: [SVM / KNN / MLP], Recall = [..], F1 = [..]
- Validación cruzada (5 folds): [media ± desviación]
- K-Means: k = [..] (justificación en el informe)
- Q-Learning: recompensa media final ≈ [..] por episodio
- CNN: Accuracy = [..], Recall = [..], F1 = [..]

## Limitaciones conocidas

- La etiqueta `target` del dataset coincide con la regla R01 (`fiebre > 38.5` y `tos_seca == 1`). Los modelos de ML reaprenden esa regla, por lo que el dataset parece sintético.
- Las reglas R03, R06 y R08 no se activan con pacientes del dataset, porque sus valores quedan fuera del rango observado.
- PneumoniaMNIST contiene radiografías pediátricas, mientras que los pacientes tabulares son adultos. La demostración multimodal empareja ambos de forma ilustrativa.
- El dataset no incluye sexo ni etnia, así que no se pudo auditar sesgo por esos grupos.
- Este sistema es un prototipo académico. **No sustituye el juicio de un profesional de la salud.**

## Uso de IA

Se usó IA como copiloto técnico. Cada bloque fue revisado, ejecutado y comentado por las integrantes. La bitácora de prompts está en el Anexo del informe.
