MENTE EN FORMA — PWA V2
========================

Incluye:
- Programa de 12 semanas con 24 retos de escritura, comprensión lectora, retención, síntesis, vocabulario y agilidad mental.
- Rúbrica de autoevaluación y feedback orientativo sobre señales observables del texto.
- Segunda versión para practicar la revisión deliberada.
- Repaso espaciado: los conceptos vuelven antes cuando fallas y se espacian progresivamente cuando aciertas.
- Perfil de áreas a reforzar, XP, niveles, rachas, logros, historial y estadísticas.
- Guardado local en el navegador, exportación/importación del progreso y caché PWA básica.

IMPORTANTE SOBRE LA CORRECCIÓN
Esta versión no llama a un modelo de IA. El análisis del texto es local y heurístico: detecta algunas señales (longitud, expresiones vagas, repeticiones, puntuación y conectores) y combina eso con una rúbrica que marcas tú. No puede juzgar con fiabilidad la calidad semántica completa, la gramática avanzada ni la solidez real de los argumentos. No se envía el texto a ningún servidor.

INSTALAR EN IPHONE
1. Sube los archivos de esta carpeta a un repositorio de GitHub.
2. En el repositorio: Settings > Pages > Deploy from a branch.
3. Selecciona la rama main y la carpeta /(root), y guarda.
4. Cuando GitHub Pages publique la URL HTTPS, ábrela en Safari en el iPhone.
5. Pulsa Compartir > Añadir a pantalla de inicio. Si aparece la opción, activa "Abrir como app web".
6. Abre la app desde el icono creado. El progreso se guarda en ese navegador/dispositivo.

NOTAS
- No abras el HTML directamente desde la app Archivos para instalarla: necesita una URL HTTPS para funcionar como PWA.
- Para transferir el progreso, usa Exportar mi progreso e Importar progreso.
- Para una futura versión con corrección generativa real, hace falta un backend seguro que invoque un modelo de IA; no es recomendable guardar una clave API dentro del HTML público.
