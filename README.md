# Monitoreo de giroscopioen Tiempo Real

Este es un sistema de monitoreo de giroscopio web ligero diseñado para capturar coordenadas dimensionales ($X, Y$) desde un sensor remoto mediante **Sockets TCP/IP** y proyectar su posición en tiempo real sobre una interfaz web con una cuadrícula dinámica de 5x5.

El proyecto usa una app de Android desarrollada por el docente José Fernando Poblete Cabezas (JotaEfePeCe)

---

##  Características Clave

* **Conexión Robusta por Sockets:** Conexión directa a nivel de transporte (TCP) para recibir cadenas de datos limpias del sensor de giroscopio de android.
* **API Asíncrona (Formato JSON):** El servidor Flask expone un endpoint (`/data`) que procesa y sirve los datos bajo demanda.
* **Interfaz de Usuario Fluida (No-Refresh):** Implementación de Vanilla JavaScript (`Fetch API`) en el frontend para actualizar los datos en segundo plano cada 2 segundos sin parpadeos molestos.
* **Diseño Moderno y Limpio:** Cuadrícula interactiva de 5x5 que mapea las coordenadas continuas en una matriz visual, con efectos de escala y sombras dinámicas para resaltar la posición actual.

---

##  Arquitectura del Sistema

El flujo de datos del ecosistema funciona de la siguiente manera:

1. **El Sensor (XYaTCPfull):** Transmite datos brutos en formato texto (ej: `X:1.2,Y:-0.5`) a través del puerto `12345`.
2. **El Servidor Backend (`app.py`):** Escucha el socket, parsea la información, corrige el orden de los ejes y la empaqueta en un formato estructurado JSON.
3. **El Frontend (`index.html`):** Consume el JSON continuamente, calcula a qué cuadrante/celda pertenece la coordenada matemática e ilumina la interfaz gráfica.

---

##  Estructura del Proyecto

```text
├── XYaTCPfull.apk			# Aplicación android que envía información X e Y del giroscopio
├── app.py                  # Servidor Backend (Flask + Sockets)
└── templates/
    └── index.html          # Interfaz de usuario (HTML5, CSS3, JS)

---

##	Desarrollado por Maickol Molina y Bastian Urra.

