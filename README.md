# Eimendi Gym — Eider Mendiburu

Aplicación web progresiva (PWA) para planificar tus entrenamientos de gimnasio, registrar máquinas, mancuernas, bíceps, tríceps y cualquier ejercicio, y seguir tu evolución de peso corporal y progresión de cargas (kg y repeticiones) con gráficos interactivos.

## Características principales

- **Configuración inicial única:** Solo la primera vez pide nombre, objetivo, nivel, días disponibles, equipamiento y peso corporal actual. Después entra directamente a tu semana de entrenamiento.
- **Generador semanal inteligente:** Organiza automáticamente tus sesiones según cuántos días entrenes (2 a 6 días), tu equipamiento y tu enfoque:
  - Adelgazar / Pérdida de grasa
  - Tonificar / Definición
  - Parte de arriba (Tren Superior)
  - Parte de abajo (Tren Inferior / Glúteo y Pierna)
  - Todo el cuerpo (Full Body & Fuerza)
- **Catálogo completo + ejercicios personalizados:** Máquinas, mancuernas, barras, poleas, peso corporal, kettlebells, bandas y cardio organizados por grupo muscular (Pecho, Espalda, Cuádriceps/Pierna, Glúteo/Femoral, Hombros, Bíceps, Tríceps, Core y Cardio).
- **Registro detallado de sesiones:** Series, repeticiones, peso (kg), checkbox de serie completada, notas, edición libre de cada día y cronómetro de descanso integrado.
- **Evolución y gráficos interactivos (100% offline):**
  - Gráfico de evolución del **peso corporal** con línea de objetivo y balance total.
  - Gráfico por **ejercicio** (Peso máximo, Repeticiones, Volumen total o 1RM estimado) con indicadores automáticos de si subiste de peso, hiciste más repeticiones o mejoraste volumen.
  - Récords personales (PR) e historial sesión a sesión.
- **100% Offline e instalable en móvil:** Sin dependencias externas. Puedes subirla a GitHub Pages e instalarla en Android e iPhone desde el navegador.
- **Copia de seguridad:** Exporta e importa todos tus datos en formato JSON.

## Cómo publicarla en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo `eimendi-gym`).
2. Sube los archivos `index.html`, `manifest.json`, `sw.js`, `apple-touch-icon.png`, `icon-192.png` e `icon-512.png`.
3. En **Settings → Pages**, selecciona la rama `main` y guarda.
4. En 1-2 minutos tendrás tu enlace listo para abrir e instalar en el móvil.

