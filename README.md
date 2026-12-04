# Habita AR — aplicación web móvil

Prototipo web progresivo inspirado en el concepto del repositorio Curso de Realidad Aumentada con Unity.

## Incluye
- Diseño adaptable a móvil y escritorio.
- Catálogo con filtros.
- Visor 3D interactivo con modelos GLB locales de silla, mesa y sofá (geometría de demostración).
- Botón de realidad aumentada mediante `<model-viewer>` y modos WebXR / Scene Viewer / Quick Look cuando el dispositivo y navegador lo soportan.
- Compartir y modo PWA básico.

## Cómo probar
1. Descomprime el ZIP.
2. Publica la carpeta en un hosting HTTPS (por ejemplo GitHub Pages, Netlify o Vercel).
3. Abre la URL desde Chrome en Android.
4. Selecciona un mueble y prueba el visor 3D. En un dispositivo compatible, pulsa "Ver en mi espacio".

Para probar localmente, ejecuta un servidor estático desde esta carpeta, por ejemplo:
`python -m http.server 8000`
y abre `http://localhost:8000`. La función AR requiere HTTPS o localhost y soporte del dispositivo.

## Importante
Este es un prototipo funcional de interfaz y visualización 3D, no una reproducción exacta del proyecto Unity. Los modelos son bloques geométricos originales de demostración; sustitúyelos por modelos GLB/USDZ de muebles reales para un producto final. La disponibilidad de AR depende del navegador, sistema operativo y hardware. La carga de model-viewer utiliza un módulo externo de Google servido por CDN.
