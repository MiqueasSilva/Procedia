# Procedia Studio

**Generador profesional offline de instructivos técnicos (SOP), manuales con fotografías de planta y videos operativos Full HD con seguimiento inteligente de puntero.**

> Diseñado para trabajar 100 % en local en Windows (sin nube, sin cuentas externas ni envío de datos).

---

## Descarga e Instalación (Windows 10 / 11 — 64 bits)

1. Ingresá a la página oficial de descargas: **[Descargar Última Versión (Releases)](https://github.com/MiqueasSilva/Procedia/releases/latest)**.
2. Descargá una de las dos opciones de la última versión:
   - **`ProcediaStudio_2.0.0_x64-setup.exe`** *(Recomendado)*: Instalador clásico de Windows con acceso directo e instalación automática de WebView2 si tu equipo no lo tiene.
   - **`ProcediaStudio_2.0.0_Portable.exe`**: Versión ejecutable directa sin instalación.
3. Ejecutá el archivo descargado.

> **Nota sobre Windows Defender SmartScreen:** Como es una aplicación independiente sin certificado de firma digital comercial, la primera vez que la abras Windows puede mostrar *"Windows protegió su PC"*. Hacé clic en **«Más información» → «Ejecutar de todas formas»** para continuar.

---

## Guía Rápida de Uso

### 1. Primer inicio y acceso local
- Al abrir **Procedia Studio** por primera vez, definí tu **contraseña local de acceso** (se almacena cifrada únicamente en tu PC con SHA-256 + sal única).
- Cada usuario mantiene su propia biblioteca independiente en su carpeta de datos de Windows; ningún proyecto o captura personal se comparte ni sale de tu equipo.

### 2. Organización por Proyectos y Filtros
- En la barra lateral izquierda creá **Carpetas de Proyectos** con código, nombre, cliente/sector y color identificador.
- Filtrá todos tus instructivos y videos por **texto**, **tipo** (`Instructivos SOP`, `Videos`, `Con Audio`) o **rango de fechas** (`Hoy`, `Últimos 7 días`, `Este mes` o fechas personalizadas) y agrupalos por proyecto o fecha.

### 3. Tres formas de crear documentación
Desde el panel principal podés elegir el flujo que mejor se adapte a tu trabajo:

| Modo | Ideal para... | Qué hace automáticamente |
|---|---|---|
| **Captura por Pasos (SOP)** | Documentar software (PLC, HMI, SCADA, ERP, Web) | Captura pantalla en cada clic o `Enter`, lee el texto del botón con **OCR nativo de Windows**, redacta el título y opcionalmente graba tu voz con micrófono. |
| **Video + Foco de Puntero** | Mostrar procesos continuos en pantalla | Graba video en alta definición registrando la trayectoria y clics del puntero para generar bloques automáticos de **auto-zoom suave**. |
| **Manual con Fotos Reales** | Documentar tableros eléctricos, borneras o maquinaria física | Crea un instructivo listo para subir fotos desde tu PC y marcar **puntos de zoom** opcionales sobre componentes exactos. |

### 4. Edición avanzada de pasos, fotos y audio/video
- **Guion y anotaciones:** Arrastrá pasos para reordenar, fusioná pasos consecutivos, agregá notas técnicas/advertencias y dibujá **flechas, recuadros, insignias numeradas o desenfoque** (para ocultar contraseñas o IPs).
- **Reemplazar por foto real:** En cualquier paso podés usar **«Usar Foto Real de Máquina»** y elegir un punto de zoom sobre un botón o bornera específica.
- **Estudio de Video y Audio (Full HD 1080p):**
  - Mové el cabezal rojo y tocá **«Cortar en cabezal»** para dividir tu audio.
  - Tocá cualquier segmento de audio o foco de zoom y presioná **`Supr`** (Delete) para eliminarlo al instante.
  - Usá **`Ctrl + Z`** (o el botón *Deshacer*) para revertir ediciones.
- **Paseo Interactivo Integrado:** Tocá **«Paseo Interactivo»** en la barra superior para recorrer paso a paso todas las herramientas directamente sobre la interfaz real.

### 5. Atajos globales durante la grabación
- `Ctrl + Shift + S` — Capturar paso manual al instante.
- `Ctrl + Shift + P` — Pausar / reanudar grabación y micrófono.
- `Ctrl + Shift + X` — Finalizar grabación y abrir el editor.

*(Los atajos, el idioma del motor OCR y el alcance multi-monitor —solo ventana activa, monitor del cursor o escritorio completo— se configuran desde el botón de engranaje).*

### 6. Exportación y envío directo
- **Manual PDF (A4):** Portada institucional personalizable con logotipo, ficha técnica, advertencias y capturas/fotos anotadas.
- **Video Animado (`.mp4` / `.webm` 1080p):** Exportación directa si no grabaste voz, o edición previa sincronizada en el estudio interno si grabaste narración.
- **HTML Autocontenido / Markdown + Assets / Copia editable (`.sop.json`).**
- **Envío rápido:** Botones integrados para preparar y compartir el PDF o Video por **WhatsApp Web** o **Outlook**.

---

## Privacidad y Seguridad
- Funcionamiento **100 % offline** sin telemetría, servidores externos ni subidas a la nube.
- Escritura atómica en disco con respaldo `.bak` ante cortes inesperados.

---

## Copyright y Autoría

**© 2026 MS · Miqueas Silva** — Todos los derechos reservados.  
Consultá el archivo [LICENSE](LICENSE) para más detalles.
