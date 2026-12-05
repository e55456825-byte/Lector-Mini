# Lector Mini

Lector Android de documentos y mangas PDF con OCR latino y japonés. La versión 3.5 permite corregir texto seleccionado y restaurar localmente el área de letras sin conexión, sin cubrir el globo completo con un rectángulo blanco.

## Descarga directa

[Descargar Lector Mini 3.5.0 — APK ARM64-v8a](https://github.com/e55456825-byte/Lector-Mini/releases/download/v3.5.0/app-arm64-v8a-release.apk)

Consulta también la [página de la versión 3.5.0](https://github.com/e55456825-byte/Lector-Mini/releases/tag/v3.5.0) o [la versión más reciente](https://github.com/e55456825-byte/Lector-Mini/releases/latest).

## Información

- Versión 3.5, versionCode 9; Android 7.0 (API 24) o posterior.
- APK de arquitectura ARM64-v8a; tamaño aproximado 48 MB.
- La restauración neuronal MI-GAN está incluida en la APK y corre en el dispositivo; no se requiere conexión y el APK no solicita permiso INTERNET.
- Solo se sustituyen las zonas delimitadas por el OCR. El resto de la página conserva su contenido original y no se pinta una caja blanca sobre el globo.
- «Copiar OCR original» copia el texto detectado antes de que lo corrijas.
- Lo que estaba oculto bajo las letras no se puede recuperar exactamente; la restauración es una estimación y puede dejar artefactos en fondos manga complejos. Se necesita GPU compatible. Si el procesamiento no está disponible, no se escribe el cambio y el original queda intacto.
- APK de variante release firmada con clave de depuración para pruebas; no es una firma de publicación de Google Play.

SHA-256: `83f641da045d688487be141b968d416a9f82637564499ef478c870010aca1a42`
