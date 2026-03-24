# Stock Tracker — Análisis Técnico de Acciones Bursátiles

Aplicación web que descarga datos históricos de Yahoo Finance, calcula indicadores técnicos (SMA, RSI, MACD) y los visualiza con gráficos interactivos.

## Estructura del proyecto

```
acciones_bolsa/
├── backend/
│   ├── main.py            # Servidor FastAPI
│   └── requirements.txt   # Dependencias Python
├── frontend/
│   ├── index.html          # Interfaz de usuario
│   └── app.js              # Lógica del cliente
└── README.md
```

## Requisitos previos

- **Python 3.10+** instalado y disponible en el PATH.
- Conexión a internet (para Yahoo Finance y los CDNs del frontend).

## 1. Levantar el Backend

```bash
# Entrar en la carpeta del backend
cd backend

# Crear un entorno virtual (recomendado)
python -m venv venv

# Activar el entorno virtual
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Instalar dependencias
pip install -r requirements.txt

# Iniciar el servidor en http://localhost:8000
uvicorn main:app --reload
```

El endpoint estará disponible en: `http://localhost:8000/api/stock/{TICKER}?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD`

Documentación interactiva automática en: `http://localhost:8000/docs`

## 2. Abrir el Frontend

No se necesita ningún servidor especial. Hay dos opciones:

1. **Live Server (VS Code):** Clic derecho sobre `frontend/index.html` → *Open with Live Server*.
2. **Directamente en el navegador:** Abrir el archivo `frontend/index.html` haciendo doble clic.

## 3. Uso

1. Escribe un **ticker** en el campo de texto (ej. `AAPL`, `MSFT`, `TSLA`, `GOOGL`).
2. Selecciona las **fechas** de inicio y fin.
3. Pulsa **Analizar**.
4. Se mostrarán tres gráficos: precio + medias móviles, RSI y MACD.
5. Puedes analizar más tickers y los gráficos se **acumulan** sin borrar los anteriores.

## Tecnologías utilizadas

| Capa      | Tecnología                    |
|-----------|-------------------------------|
| Backend   | Python, FastAPI, Uvicorn      |
| Datos     | yfinance, pandas, pandas-ta   |
| Frontend  | HTML5, CSS (Tailwind CDN), JS |
| Gráficos  | Apache ECharts (CDN)          |
