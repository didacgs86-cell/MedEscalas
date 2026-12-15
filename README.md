# MedEscalas v1.0 preliminar
52 entradas interactivas, incluidas fórmulas y selectores. No es un producto clínicamente validado. ASIA es un selector AIS, no una evaluación ISNCSCI completa; CIWA-Ar suma puntuaciones ya obtenidas; NEWS2 solo escala de saturación 1; PSI no implementa el cribado inicial de clase I; SOFA clásico, no SOFA-2. Referencias bibliográficas enlazan a búsquedas PubMed, no todas han sido cotejadas individualmente. No usar para decisiones clínicas sin revisión independiente.

## Publicación
Subir index.html, app.js, scales.js, manifest.json, sw.js y ambos iconos a la raíz de un alojamiento estático HTTPS (por ejemplo GitHub Pages). En GitHub Pages: repositorio nuevo, subir archivos, Settings > Pages > Deploy from a branch > main / root. Abrir la URL publicada en Safari y Compartir > Añadir a pantalla de inicio. Abrir una vez con conexión para instalar caché. No se ha probado instalación en iPhone real.

## Prueba local
python -m http.server 8000, abrir http://localhost:8000. Los datos clínicos no se guardan; tema y favoritos usan localStorage. Las referencias externas requieren conexión. Para actualizar, cambiar versión de caché en sw.js.

## Validación pendiente
Revisar cada ítem y límite contra fuente primaria, realizar casos de referencia y pruebas de extremos, verificar población aplicable, traducción y versión, y revisar requisitos regulatorios antes de uso asistencial. Se comprobó sintaxis JavaScript, no validación clínica ni pruebas de navegador completas.
