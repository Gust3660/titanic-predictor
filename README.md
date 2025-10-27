# 🚢 Titanic Survival Predictor

Aplicación web completa con Django que predice si sobrevivirías al hundimiento del Titanic usando Machine Learning.

## 🚀 Características

- **Backend Django**: API REST para predicciones
- **Machine Learning**: Modelo Random Forest entrenado con datos reales del Titanic
- **Frontend Separado**: HTML, CSS y JavaScript puros
- **Responsive Design**: Funciona en móviles y escritorio
- **Despliegue en Nube**: Listo para Railway, Render, Heroku, Vercel y Docker

## 📋 Requisitos

- Python 3.8+
- pip

## 🛠️ Instalación Local

1. **Clonar el repositorio**
\`\`\`bash
git clone <tu-repo>
cd titanic-predictor
\`\`\`

2. **Crear entorno virtual**
\`\`\`bash
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
\`\`\`

3. **Instalar dependencias**
\`\`\`bash
pip install -r requirements.txt
\`\`\`

4. **Descargar dataset y entrenar modelo**
\`\`\`bash
python scripts/download_and_train.py
\`\`\`

5. **Ejecutar migraciones**
\`\`\`bash
python manage.py migrate
\`\`\`

6. **Recolectar archivos estáticos**
\`\`\`bash
python manage.py collectstatic --noinput
\`\`\`

7. **Iniciar servidor**
\`\`\`bash
python manage.py runserver
\`\`\`

8. **Abrir en navegador**
\`\`\`
http://localhost:8000
\`\`\`

## 🧪 Ejecutar Tests

\`\`\`bash
python manage.py test
\`\`\`

## 🌐 Despliegue en la Nube

Ver [DEPLOYMENT.md](DEPLOYMENT.md) para instrucciones detalladas de despliegue en:

- Railway (Recomendado)
- Render
- Heroku
- Vercel
- Docker

### Despliegue Rápido en Railway

\`\`\`bash
# Instalar Railway CLI
npm i -g @railway/cli

# Login
railway login

# Desplegar
railway up
\`\`\`

## 📊 Modelo de Machine Learning

El modelo utiliza las siguientes características para predecir supervivencia:

- **Clase del pasajero** (1ra, 2da, 3ra)
- **Sexo**
- **Edad**
- **Número de hermanos/cónyuges a bordo**
- **Número de padres/hijos a bordo**
- **Tarifa pagada**
- **Puerto de embarque** (Cherbourg, Queenstown, Southampton)

**Precisión del modelo**: ~80%

### Entrenar modelo manualmente

\`\`\`bash
python scripts/download_and_train.py
\`\`\`

### Probar modelo

\`\`\`bash
python scripts/test_model.py
\`\`\`

## 🎯 API Endpoints

### POST /api/predict/

Predice la supervivencia basada en características del pasajero.

**Request Body:**
\`\`\`json
{
  "pclass": 1,
  "sex": "female",
  "age": 25,
  "sibsp": 0,
  "parch": 0,
  "fare": 100,
  "embarked": "C"
}
\`\`\`

**Response:**
\`\`\`json
{
  "survived": true,
  "probability": {
    "death": 0.23,
    "survival": 0.77
  },
  "message": "¡Excelentes probabilidades de supervivencia! 🎉",
  "advice": "Tus características te dan muy buenas chances.",
  "input_data": {
    "pclass": 1,
    "sex": "female",
    "age": 25,
    "sibsp": 0,
    "parch": 0,
    "fare": 100,
    "embarked": "C"
  }
}
\`\`\`

### GET /api/model-info/

Obtiene información y estadísticas del modelo.

**Response:**
\`\`\`json
{
  "model_type": "RandomForestClassifier",
  "accuracy": {
    "train": 0.85,
    "test": 0.82,
    "cross_validation_mean": 0.81,
    "cross_validation_std": 0.03
  },
  "features": ["pclass", "sex", "age", "sibsp", "parch", "fare", "embarked_C", "embarked_Q", "embarked_S"],
  "feature_importance": [...]
}
\`\`\`

### GET /api/health/

Verifica el estado de la API.

**Response:**
\`\`\`json
{
  "status": "healthy",
  "model_loaded": true,
  "message": "API funcionando correctamente"
}
\`\`\`

## 📁 Estructura del Proyecto

\`\`\`
titanic-predictor/
├── titanic_project/       # Configuración Django
│   ├── settings.py        # Configuración principal
│   ├── urls.py           # URLs principales
│   └── wsgi.py           # WSGI application
├── predictor/            # App principal
│   ├── views.py          # Vistas y API endpoints
│   ├── urls.py           # URLs de la app
│   └── tests.py          # Tests unitarios
├── templates/            # Templates HTML
│   └── index.html        # Página principal
├── static/              # Archivos estáticos
│   ├── css/
│   │   └── styles.css   # Estilos CSS
│   └── js/
│       └── app.js       # JavaScript
├── scripts/             # Scripts de ML
│   ├── download_and_train.py  # Descarga y entrena modelo
│   └── test_model.py          # Prueba el modelo
├── ml_models/           # Modelos entrenados
│   ├── titanic_model.pkl      # Modelo serializado
│   └── model_metadata.json    # Metadatos del modelo
├── data/                # Datasets
│   ├── titanic_raw.csv        # Datos crudos
│   └── titanic_processed.csv  # Datos procesados
├── requirements.txt     # Dependencias Python
├── build.sh            # Script de build
├── Dockerfile          # Configuración Docker
├── docker-compose.yml  # Docker Compose
├── Procfile           # Heroku
├── railway.json       # Railway
├── render.yaml        # Render
├── vercel.json        # Vercel
└── README.md          # Este archivo
\`\`\`

## 🔧 Tecnologías Utilizadas

### Backend
- Django 5.0
- scikit-learn
- pandas
- numpy
- gunicorn

### Frontend
- HTML5
- CSS3 (Variables CSS, Flexbox, Animations)
- JavaScript (ES6+, Fetch API)

### Machine Learning
- Random Forest Classifier
- Validación cruzada
- Análisis de importancia de características

### Deployment
- WhiteNoise (archivos estáticos)
- django-cors-headers (CORS)
- Docker
- Railway / Render / Heroku

## 📈 Métricas del Modelo

El modelo fue entrenado con el dataset histórico del Titanic:

- **Total de pasajeros**: 891
- **Precisión en entrenamiento**: ~85%
- **Precisión en prueba**: ~82%
- **Validación cruzada (5-fold)**: ~81% ± 3%

### Características más importantes:

1. Sexo (0.28)
2. Tarifa (0.26)
3. Edad (0.21)
4. Clase (0.15)
5. Puerto de embarque (0.10)

## 🤝 Contribuir

Las contribuciones son bienvenidas. Por favor:

1. Fork el proyecto
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Notas de Desarrollo

### Agregar nuevas características al modelo

1. Edita `scripts/download_and_train.py`
2. Agrega las nuevas features a `feature_columns`
3. Actualiza `predictor/views.py` para aceptar las nuevas features
4. Re-entrena el modelo: `python scripts/download_and_train.py`

### Cambiar el modelo de ML

Puedes reemplazar Random Forest con otros modelos:

\`\`\`python
from sklearn.linear_model import LogisticRegression
from sklearn.svm import SVC
from sklearn.neural_network import MLPClassifier

# En download_and_train.py
model = LogisticRegression()  # o SVC() o MLPClassifier()
\`\`\`

## 🐛 Troubleshooting

### El modelo no se encuentra

\`\`\`bash
python scripts/download_and_train.py
\`\`\`

### Archivos estáticos no cargan

\`\`\`bash
python manage.py collectstatic --noinput
\`\`\`

### Error de CORS

Verifica que `django-cors-headers` esté instalado y configurado en `settings.py`.

## 📄 Licencia

MIT License - ver [LICENSE](LICENSE) para más detalles.

## 👨‍💻 Autor

Creado con ❤️ usando Django y Machine Learning

## 🙏 Agradecimientos

- Dataset del Titanic de [Seaborn](https://github.com/mwaskom/seaborn-data)
- Inspirado en el famoso desafío de Kaggle

---

**¿Preguntas?** Abre un issue en GitHub.

**¿Te gustó el proyecto?** Dale una ⭐ en GitHub.
