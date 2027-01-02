# Colombia Top AI Studio — Autodesk Civil 3D 2027

Suite profesional de **Colombia Top** con inteligencia artificial integrada directamente en **Autodesk Civil 3D 2027**, diseñada para agilizar flujos de trabajo reales de topografía, diseño vial e ingeniería en **cualquier país**: se adapta automáticamente a tu **idioma**, **sistema de coordenadas** (UTM, WGS84, ETRS89, NAD83, SIRGAS, etc.) y **normativa técnica**, incluyendo además un **módulo geodésico y catastral avanzado para Colombia** (**MAGNA-SIRGAS CTM12**, IGAC, INVIAS y RAS).

> **Página oficial de descarga (recomendada):** [**colombiatop-ia.github.io/ColombiaTop-AI-Studio**](https://colombiatop-ia.github.io/ColombiaTop-AI-Studio/)

> **Versión actual:** **`v2.1.8`** *(Actualizada: **Auto-estilos nativos bilingües sin plantilla `.dwt`**, **aislamiento universal en mini-viewport de localización**, **detección automática de vías existentes**, **mejora del chat para lectura de PDFs y visualización de comillas/adjuntos**, **Juego automático de planos catastrales en Espacio Papel + PDF multipágina** con **grilla de coordenadas, flecha de norte y barra de escala 100 % nativas**, **resaltado `ANSI31`**, **aislamiento de colindantes inmediatos**, **logo personalizable en rótulo** y **paneles informativos adaptativos**, **Site independiente `PREDIO_MAYOR` + `SUBLOTES`**, **subdivisión predial nativa exacta en frentes curvos**, **renumeración por trayectoria**, **respuestas en ~2 segundos** con **`Gemini 3.5 Flash-Lite`**, **Puente QGIS Desktop (`.qgs`)**, **ArcGIS Online / REST**, **capas WMS/XYZ**, **importación `.geojson`/`.kml`/`.kmz`**, aviso automático de actualizaciones, 4 pestañas integradas, panel **`📊 Ver uso`** y desinstalación sin residuos)*  
> **Licencia:** Software comercial propietario protegido (no es MIT ni código abierto). Consulta [`TERMINOS_DE_USO_LICENCIA.txt`](TERMINOS_DE_USO_LICENCIA.txt), [`DESCARGO_DE_RESPONSABILIDAD.md`](DESCARGO_DE_RESPONSABILIDAD.md) y [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt).

---

## Descarga oficial (`v2.1.8`)

- **Descarga directa (1 clic):** [**`ColombiaTop_AI_Studio_v2.1.8.zip`**](https://github.com/ColombiaTop-IA/ColombiaTop-AI-Studio/releases/latest/download/ColombiaTop_AI_Studio_v2.1.8.zip) (`38.61 MB`)
- **Página de versiones (Releases):** [Ver última versión publicada](https://github.com/ColombiaTop-IA/ColombiaTop-AI-Studio/releases/latest)
- **Verificación de integridad (`SHA-256`):**
  ```text
  B069ACE89CB74F20E3AD6635335647D5C0D98CE31FD8E310F7BE8A76DF6AE1F7
  ```

---

## Novedades en `v2.1.8` — Auto-estilos nativos, aislamiento universal y mejoras de chat

- **🎨 Auto-estilos nativos bilingües sin `.dwt`:** al subdividir un dibujo nuevo o sin estilos propios, crea automáticamente estilos limpios (`CTOP_Parcela_Sublote`, `CTOP_Parcela_Matriz` y etiquetas dinámicas de área y linderos en español o inglés) y ajusta la escala anotativa inicial de dibujos `1:1` a `1:500` de forma segura.
- **🗺️ Aislamiento universal en localización y detección vial:** el recuadro `LOCALIZACIÓN EN PREDIO MAYOR` ahora congela cualquier capa ajena del dibujo del cliente (vías, cercas, textos o puntos en cualquier nomenclatura), y detecta automáticamente capas viales existentes para evitar duplicar el rótulo externo `"VÍA"`.
- **💬 Asistente y visualización de chat mejorados:** ejecución directa en 1 paso de `civil3d_parcel_sheet_set` a partir de PDFs o datos de carpeta, y corrección visual en la burbuja del usuario para mostrar comillas y chips de adjuntos correctamente.

## Novedades en `v2.1.7` — Juego automático de planos catastrales en Espacio Papel y PDF multipágina

- **🗂️ DWG maestro + PDF multipágina en 1 paso:** genera automáticamente todas las presentaciones en Espacio Papel (`01_PREDIO_MAYOR`, `02_SUBDIVISION` y `03_LOTE_1..N`) en formatos ISO `A4` a `A0` (horizontal o vertical) junto con el PDF multipágina validado.
- **🧭 Grilla, norte y barra de escala 100 % nativas:** inserta el sistema de referencia proyectado (o geográficas), flecha de norte y barra de escala dinámicas vinculadas directamente a cada Viewport con escalamiento automático según la escala de la lámina (`1:250`, `1:500`, etc.).
- **🎯 Resaltado, colindantes inmediatos y localización:** sombreado `ANSI31` suave en el lote protagonista, visibilidad aislada únicamente de sus colindantes inmediatos (`COLINDANTE: LOTE X`) y mini-viewport de localización en el predio mayor.
- **🏷️ Logo personalizable y paneles informativos adaptativos:** permite insertar el logo de tu empresa o cliente en el rótulo (`logoImagePath`) y añade dinámicamente **Resumen de Linderos / Subdivisión**, **Convenciones** y **Notas Técnicas** (`technicalNotes`) según el espacio libre real bajo cada tabla `ACAD_TABLE` sin solapes.

## Novedades en `v2.1.6` — Predio mayor independiente y 100 % de linderos acotados

- **🗂️ Site independiente `PREDIO_MAYOR`:** crea automáticamente el globo matriz completo intacto en su propio sitio nativo de Civil 3D con área (`m²` y `ha`), perímetro total y sus linderos exteriores acotados por separado.
- **📐 Los 4 lados de cada lote 100 % acotados:** parte exactamente los bordes exteriores y los sub-arcos circulares en cada línea divisoria para que todos los frentes delanteros, traseros, laterales y divisorios queden etiquetados dinámicamente sin duplicar linderos compartidos.
- **🧩 Opción de 1 Site por lote (`sitePerLot`):** permite aislar cada lote individual en su propio sitio cuando el proyecto lo requiere.

## Novedades en `v2.1.5` — Precisión exacta en frentes curvos y arcos circulares

- **🎯 Subdivisión predial exacta sobre arcos circulares:** cada línea divisoria ahora se ajusta analíticamente sobre el arco real del contorno (sin depender de cuerdas aproximadas), funcionando en los 3 modos de corte (*paralelo*, *pivote* y *frentera*).
- **📏 Longitud real de arco en frentera:** los cortes por ancho de frentera o partes iguales miden y ubican los linderos sobre la longitud curva real del frente y su normal exacta.
- **✅ Precisión verificada en coordenadas reales (CTM12):** discretización adaptativa con flecha máxima de `0.5 mm` y prueba real en predios curvos generando parcelas 100 % nativas de Civil 3D y etiquetas dinámicas sin textos planos.

## Novedades en `v2.1.4` — Subdivisión y renumeración predial nativa

- **📐 Subdivisión predial 100 % nativa y dinámica:** divide parcelas existentes o polilíneas cerradas (incluyendo formas cóncavas en L/U y linderos curvos) en objetos nativos de Civil 3D (`Site`, `Parcel`, `ParcelSegment` y etiquetas dinámicas de área y linderos; **0 textos planos**).
- **🎯 Tres modos de corte exactos:** paralelo (*Slide Line*), por pivote (*Swing Line*) y por frentera (*Frontage*), por número de partes iguales, áreas exactas en m² (con remanente automático) o porcentajes, con modo simulación (`dryRun`).
- **🔢 Renumeración por trayectoria:** renumera lotes siguiendo una polilínea o alineamiento guía en dos pasadas sin colisiones (sentido directo o inverso).
- **🗺️ Precisión verificada en coordenadas reales (CTM12):** resolución de topología en dos transacciones para aplicar nombres, prefijos y etiquetas de área correctamente aunque el predio esté a millones de metros del origen.

## Novedades en `v2.1.3` — Respuestas en ~2 segundos y control total de capas/abscisado

- **⚡ Velocidad instantánea (~2 s por orden):** **`Gemini 3.5 Flash-Lite`** pasa a ser el modelo principal recomendado (cuota libre), eliminando la espera de ~25 s; **`Gemini 4 Hydrogen`** sigue disponible como respaldo y para razonamiento profundo.
- **🗂️ Creación directa de capas en 1 paso:** agrega cualquier capa con su color ACI al instante sin errores de código.
- **📐 Abscisado y estacas configurables:** indica directamente progresivas cada `10 m` y estacas cada `5 m` (o el intervalo que prefieras) al crear alineamientos horizontales desde polilíneas.

## Novedades en `v2.1.2` — Failover inteligente y Dictado limpio

- **🛡️ Corte inteligente de espera (`25 s`):** si un servidor externo tarda demasiado o devuelve `503`, cambia automáticamente al siguiente modelo disponible sin quedarse esperando.
- **🎙️ Dictado por voz sin cortes (`Alt + V`):** interfaz más limpia y confiable (clic para hablar sin límite de pausas → clic para enviar o revisar); se retiró el modo de escucha continua para evitar disparos accidentales.

## Novedades en `v2.1.1` — Motor IA más ágil y herramientas directas

- **🧠 Radiografía viva del plano desde el primer segundo:** el asistente conoce automáticamente tu CRS, puntos por descripción, grupos, polilíneas, superficies y alineamientos antes de responder.
- **⚡ Herramientas directas de 1 solo paso:** unir puntos COGO por descripción (*ej. `EJE`, `BORDE`*) con polilínea 2D/3D y crear alineamientos horizontales desde cualquier polilínea eligiendo extremo inicial y progresiva `0+000`.
- **🛡️ Mayor estabilidad:** soporte de múltiples herramientas por turno y estado legible en español en tiempo real.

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

1. **Instalar:** Cierra Autodesk Civil 3D 2027, descomprime **todo** el contenido de `ColombiaTop_AI_Studio_v2.1.8.zip` en una carpeta y ejecuta **`instalar.bat`**.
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
