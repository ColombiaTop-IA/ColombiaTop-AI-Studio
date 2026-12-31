# Colombia Top AI Studio — Autodesk Civil 3D 2027

Suite profesional de **Colombia Top** con inteligencia artificial integrada directamente en **Autodesk Civil 3D 2027**, diseñada para agilizar flujos de trabajo reales de topografía, diseño vial e ingeniería en **cualquier país**: se adapta automáticamente a tu **idioma**, **sistema de coordenadas** (UTM, WGS84, ETRS89, NAD83, SIRGAS, etc.) y **normativa técnica**, incluyendo además un **módulo geodésico y catastral avanzado para Colombia** (**MAGNA-SIRGAS CTM12**, IGAC, INVIAS y RAS).

> **Versión actual:** **`v2.1.1`** *(Nueva: **motor IA más ágil e inteligente** con **radiografía viva del plano**, **herramientas directas de 1 paso** para unir puntos por descripción en polilínea 3D y crear alineamientos horizontales desde polilíneas, **respaldo automático de modelo** ante saturación `503` y **Manos Libres renovado** con búfer previo para no cortar tu voz; además: **Puente completo con QGIS Desktop (`.qgs`)**, **ArcGIS Online / REST**, **capas públicas WMS y XYZ**, **importación `.geojson` / `.kml` / `.kmz` al DWG**, **dibujo Satélite → Civil 3D**, aviso automático de actualizaciones, 4 pestañas integradas `Chat / Navegador / YouTube / WhatsApp`, panel **`📊 Ver uso`** y desinstalación limpia sin residuos)*  
> **Licencia:** Software comercial propietario protegido (no es MIT ni código abierto). Consulta [`TERMINOS_DE_USO_LICENCIA.txt`](TERMINOS_DE_USO_LICENCIA.txt), [`DESCARGO_DE_RESPONSABILIDAD.md`](DESCARGO_DE_RESPONSABILIDAD.md) y [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt).

---

## Descarga oficial (`v2.1.1`)

- **Descarga directa (1 clic):** [**`ColombiaTop_AI_Studio_v2.1.1.zip`**](https://github.com/ColombiaTop-IA/ColombiaTop-AI-Studio/releases/latest/download/ColombiaTop_AI_Studio_v2.1.1.zip) (`38.50 MB`)
- **Página de versiones (Releases):** [Ver última versión publicada](https://github.com/ColombiaTop-IA/ColombiaTop-AI-Studio/releases/latest)
- **Verificación de integridad (`SHA-256`):**
  ```text
  9119C5BE04A93214056B0157FCE50780E57A2A22CEFD67D5F47E4AFCD64A2E8A
  ```

---

## Novedades en `v2.1.1` — Motor IA más ágil y Voz Manos Libres mejorada

- **🧠 Radiografía viva del plano desde el primer segundo:** el asistente conoce automáticamente tu CRS, puntos por descripción, grupos, polilíneas, superficies y alineamientos antes de responder.
- **⚡ Herramientas directas de 1 solo paso:** unir puntos COGO por descripción (*ej. `EJE`, `BORDE`*) con polilínea 2D/3D y crear alineamientos horizontales desde cualquier polilínea eligiendo extremo inicial y progresiva `0+000`.
- **🛡️ Mayor estabilidad y rapidez:** soporte de múltiples herramientas por turno, cambio automático a modelo de respaldo si un servidor devuelve saturación (`503`) y estado legible en español en tiempo real.
- **🎧 Manos Libres renovado:** captura continua con búfer previo (~0.75 s) para no comerse la primera palabra, paciencia natural de silencio (`2.4 s`), frases largas de hasta `45 s` y botón **`✅ Enviar ya`**.

## Novedades en `v2.1.0` — Puente SIG (QGIS, ArcGIS y Google Earth)

- **🟢 Abrir en QGIS Desktop en 1 clic:** genera un proyecto **`.qgs`** listo con el sistema de coordenadas del proyecto, capas **GeoJSON** separadas y estilizadas (*Ejes, Superficies TIN, Polilíneas, Polígonos y Puntos COGO*) y mapas base satelitales **Esri / OpenStreetMap**.
- **🌐 ArcGIS Online y capas SIG en vivo:** abre tu proyecto centrado en **ArcGIS Online Map Viewer**, cambia entre 6 mapas base (*Satélite Esri, Google Híbrido, ArcGIS Calles, ArcGIS Relieve, OpenStreetMap y OpenTopoMap*) y superpón servicios públicos **ArcGIS REST (`MapServer`)**, **WMS (OGC)** o **XYZ** con control de opacidad.
- **📥 Importar `.geojson`, `.kml` o `.kmz` directo al DWG:** trae capas de **QGIS**, **ArcGIS**, **Google Earth** o recibidas por **WhatsApp**, reproyectándolas automáticamente al sistema de coordenadas del plano.
- **✏️ Dibujar sobre el satélite hacia Civil 3D:** traza puntos COGO, polilíneas o polígonos cerrados sobre la imagen satelital y créalos directamente en el dibujo activo.

---

## Requisitos del sistema

- **Sistema operativo:** Windows 10 / 11 (64 bits)
- **Software base:** Autodesk Civil 3D 2027
- **Componente web:** Microsoft WebView2 (ya incluido en Windows 11)
- **No** requiere instalar Python, Node.js, Git ni .NET por separado.

---

## Instalación y activación en 4 pasos

1. **Instalar:** Cierra Autodesk Civil 3D 2027, descomprime **todo** el contenido de `ColombiaTop_AI_Studio_v2.1.1.zip` en una carpeta y ejecuta **`instalar.bat`**.
2. **Obtener tu código de equipo (`HWID`):** Abre Civil 3D 2027, escribe **`C3DAICHAT`** para abrir el panel **Colombia Top AI Studio**, haz clic en **`🔑 Licencia`** y pulsa **`Copiar HWID`** *(alternativa en línea de comandos: `C3DLICENSE`)*.
3. **Pedir prueba gratis de 7 días o activar un plan:** Envía tu `HWID` por WhatsApp Business para recibir tu llave firmada **`C3DL1...`**:  
   👉 [**Solicitar prueba gratis de 7 días por WhatsApp**](https://wa.me/573023853642?text=Hola%20Colombia%20Top,%20acepto%20los%20terminos%20y%20el%20descargo%20de%20responsabilidad%20y%20quiero%20activar%20mi%20prueba%20gratis%20de%207%20dias%20en%20Colombia%20Top%20AI%20Studio)
4. **Activar, configurar tu IA y personalizar tus reglas (modelo BYOK):** Pega tu llave **`C3DL1...`** dentro de **`🔑 Licencia`**, marca la casilla de aceptación del descargo, pulsa **`Activar Licencia`** (se desbloquean al instante las pestañas **`Navegador`**, **`YouTube`** y **`WhatsApp`** sin reiniciar Civil 3D) y conecta tu propia clave API (incluyendo opciones gratuitas como **Google AI Studio**, **NVIDIA NIM** o modelos locales con **Ollama**). En **`⚙️ Configuración`** puedes elegir tu **país/normativa** (o modo **Personalizado**), definir tu propio **prefijo de capas** (o dejarlo vacío) y escribir o cargar un archivo **`.txt` / `.md`** con tus **reglas de trabajo** permanentes. Incluye soporte **sin internet en campo hasta por 14 días**.

---

## Desinstalación limpia (sin residuos)

Si decides no continuar usando el software, puedes retirarlo por completo **sin afectar tus planos (`.dwg`, `.dwt`, `.csv`), carpetas de proyecto ni Autodesk Civil 3D**:
- Desde **Configuración de Windows → Aplicaciones instaladas → `Colombia Top AI Studio` → Desinstalar**,
- Desde el **Menú Inicio → `Colombia Top AI Studio` → `Desinstalar Colombia Top AI Studio`**, o
- Ejecutando **`desinstalar.bat`** dentro de la carpeta descomprimida.

Si tienes archivos descargados (WhatsApp / Navegador), el desinstalador te preguntará antes de limpiar si deseas guardar una copia en tu carpeta `Documentos`.

---

## Aviso legal y licencia propietaria

Este software se distribuye **«tal cual»** como herramienta de apoyo profesional. No sustituye el criterio ni la verificación obligatoria del topógrafo o ingeniero responsable antes de entregar planos, replantear o ejecutar obra (puntos de control, sistema de coordenadas, alturas elipsoidales vs. ortométricas, geometría vial, volúmenes, redes hidráulicas y resultados asistidos por IA).

**Colombia Top** es una iniciativa independiente y **no está afiliado, patrocinado ni respaldado por Autodesk, Inc.** ni por los proveedores de inteligencia artificial mencionados.

Al descargar, solicitar una llave, instalar o usar el software, aceptas íntegramente:
- [`DESCARGO_DE_RESPONSABILIDAD.md`](DESCARGO_DE_RESPONSABILIDAD.md)
- [`TERMINOS_DE_USO_LICENCIA.txt`](TERMINOS_DE_USO_LICENCIA.txt)
- [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt)

---

## Canales oficiales de Colombia Top

- **YouTube:** https://www.youtube.com/@ColombiaTopIA
- **WhatsApp Business (Soporte y Licencias):** https://wa.me/573023853642
- **Comunidad WhatsApp:** https://chat.whatsapp.com/LUhrPP9tppP8KdcXbKRoZA
- **TikTok:** https://www.tiktok.com/@colombiatopia
- **Instagram:** https://www.instagram.com/colombiatop.ia/
- **Facebook:** https://www.facebook.com/profile.php?id=61598181631019

---

© 2026 **Colombia Top**. Todos los derechos reservados.
