# Legal Neural Network Visualizer | Abocentra Lab

Visualizador experimental de una red neuronal artificial entrenada desde cero para detectar discordancias entre dos registros documentales ficticios.

- **Demostración pública:** [Abrir laboratorio](https://laboratorio.abocentra.com.ar/redes-neuronales/)
- **Artículos relacionados:** [Tecnología y Derecho, Estudio Vilaplana](https://estudiovilaplana.com.ar/tecnologia-y-derecho/).
- **Proyecto:** Lucas Matías Vilaplana — abogado con formación universitaria en programación y desarrollo de software. Desarrollo experimental asistido por inteligencia artificial.

## Finalidad

Explorar cómo una red neuronal aprende a partir de ejemplos, cómo se modifican sus pesos y sesgos y cómo la calidad de los datos influye sobre sus predicciones.

## Modelo y funcionamiento

| Característica | Implementación |
|---|---|
| Arquitectura | Perceptrón multicapa 2–3–1 |
| Capa oculta | 3 neuronas, activación tanh |
| Salida | 1 neurona, activación sigmoide |
| Parámetros | 9 pesos y 4 sesgos |
| Pérdida | Entropía cruzada binaria |
| Entrenamiento | Retropropagación y descenso de gradiente por lote completo |

La tarea tiene cuatro combinaciones binarias: se activa la alerta cuando exactamente uno de los registros indica la existencia de una constancia (XOR). Cada época calcula las predicciones, los gradientes medios y una actualización de los 13 parámetros. El entrenamiento es real; no se usan respuestas precalculadas.

```text
Entradas → Propagación hacia adelante → Pérdida
         → Retropropagación → Actualización de parámetros
```

## Experimentos recomendados

1. Entrená con el conjunto completo y observá la evolución de la pérdida.
2. Reiniciá con la misma semilla y elegí el conjunto incompleto.
3. Compará un conjunto desbalanceado y otro con una etiqueta errónea.
4. Variá la tasa de aprendizaje e inspeccioná neuronas, pesos, sesgos y gradientes.

El gráfico y la tabla distinguen el conjunto de entrenamiento de los cuatro casos de referencia. Estos últimos no constituyen una prueba independiente de generalización.

## Tecnologías

HTML5, CSS3, JavaScript nativo, SVG y Canvas. Sin bibliotecas externas, API ni servidor de inferencia.

## Ejecución local

Descargá o cloná el repositorio y serví la carpeta mediante Live Server en Visual Studio Code. También podés usar Python:

```bash
python -m http.server 8000
```

Abrí http://localhost:8000 en un navegador moderno.

1. Seleccioná el conjunto de entrenamiento y la semilla.
2. Entrená automáticamente o por épocas.
3. Inspeccioná cada neurona y compará las predicciones iniciales y actuales.

No necesita descargar modelos ni conectarse a un servicio de inferencia.

## Estructura

```text
legal-neural-network-visualizer/
├── index.html       # Interfaz del laboratorio
├── lab-header.css   # Encabezado común de Abocentra Lab
├── favicon.svg      # Icono del laboratorio
├── README.md        # Documentación
└── LICENSE          # Licencia MIT
```

## Limitaciones y uso responsable

La alerta se basa en una regla binaria artificial. No verifica autenticidad documental ni determina si una declaración es verdadera o falsa. No evalúa prueba judicial ni sustituye el criterio profesional.

Usá únicamente información ficticia. No ingreses datos reales o confidenciales. El laboratorio tiene fines educativos y no proporciona asesoramiento jurídico.

## Proyectos relacionados

- [Transformer Attention Visualizer](https://github.com/lucasvilaplana/transformer-attention-visualizer): visualización de atención de un Transformer.
- [Legal ML Classifier](https://github.com/lucasvilaplana/legal-ml-classifier): clasificación de consultas mediante aprendizaje automático supervisado.
- [Abocentra Lab](https://abocentra.com.ar/lab/): laboratorio de experimentación tecnológica aplicada al Derecho.

## Licencia

El código propio se distribuye bajo licencia MIT. Véase [LICENSE](LICENSE). Las bibliotecas y los modelos de terceros, cuando corresponda, mantienen sus respectivas licencias.
