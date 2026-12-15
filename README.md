# MedEscalas v1.1 · Creado por Dídac González Sans

Aplicación PWA para **uso personal** del autor. Herramienta de apoyo, no un sistema certificado de diagnóstico o prescripción. No introducir identificadores de pacientes.

## Cambios v1.1

- Autoría y uso personal visibles en la interfaz.
- Pantalla de resultados: finalidad de la escala, interpretación por puntuación, conducta clínica orientativa y advertencias.
- Texto de informe más detallado y copiable.
- Enlace a guía de consulta y estado de revisión cuando existe revisión focalizada.
- Corrección de caché offline: nueva versión para descargar `clinical-guidance.js`.
- **La revisión de algunas recomendaciones no equivale a validación integral de las 52 escalas.**

## Actualización en GitHub Pages

Subir y reemplazar en la raíz: `index.html`, `app.js`, `scales.js`, `clinical-guidance.js`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png` (y opcionalmente este README). En GitHub Settings → Pages debe estar configurado `main / (root)`. Una vez publicado, recargar la web con conexión para renovar el caché del service worker.

## Limitaciones

- ASIA es selector y no calcula examen ISNCSCI.
- NEWS2 solo incluye escala SpO₂ 1.
- PSI no clasifica automáticamente clase I.
- SOFA es la versión clásica; SOFA-2 no está implementado.
- CIWA-Ar requiere valoración previa de cada ítem.
- La atribución de autoría describe el proyecto personal; las escalas originales conservan sus autores y fuentes.
- Las recomendaciones no sustituyen protocolos locales, valoración clínica y pruebas diagnósticas.

## Prueba local

Ejecutar `python -m http.server 8000` desde la carpeta y abrir `http://localhost:8000`. Conexión HTTPS requerida para instalar PWA en teléfono. Las referencias externas requieren Internet.
