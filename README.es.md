<div align="center">

# Procedia Studio

**Aplicación de escritorio 100 % offline para Windows: Instructivos Técnicos (SOP), Manuales con Fotos de Planta y Videos Full HD con Auto-Zoom.**

*La alternativa gratuita y sin nube frente a Scribe, Tango y Screen Studio — diseñada para ingeniería, automatización PLC/HMI, soporte IT, QA y mantenimiento industrial.*

<p>
  <a href="https://github.com/MiqueasSilva/Procedia/releases/latest">
    <img src="https://img.shields.io/github/v/release/MiqueasSilva/Procedia?style=for-the-badge&color=38bdf8&label=%C3%9Altima%20Versi%C3%B3n" alt="Última Versión" />
  </a>
  <a href="https://github.com/MiqueasSilva/Procedia/releases">
    <img src="https://img.shields.io/github/downloads/MiqueasSilva/Procedia/total?style=for-the-badge&color=10b981&label=Descargas" alt="Descargas" />
  </a>
  <img src="https://img.shields.io/badge/Plataforma-Windows%2010%20%2F%2011%20(x64)-0ea5e9?style=for-the-badge&logo=windows" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Privacidad-100%25%20Offline%20%7C%20Sin%20Nube-f59e0b?style=for-the-badge" alt="100% Offline" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/Copyright-%C2%A9%202026%20Miqueas%20Silva-64748b?style=for-the-badge" alt="Copyright Miqueas Silva" />
  </a>
</p>

<p>
  <a href="README.md">English</a> &nbsp;|&nbsp; <strong>Español</strong>
</p>

<p>
  <a href="https://github.com/MiqueasSilva/Procedia/releases/latest">
    <strong>Descargar Procedia Studio v2.0.0 para Windows &rarr;</strong>
  </a>
</p>

</div>

---

## ¿Por qué usar Procedia Studio?

La mayoría de las herramientas para documentar procesos cobran suscripciones mensuales por usuario y suben capturas sensibles, direcciones IP o configuraciones internas a servidores en la nube. **Procedia Studio** corre 100 % en local dentro de tu PC con Windows.

| Característica | Procedia Studio | Scribe / Tango | Screen Studio (macOS) |
|---|---|---|---|
| **100 % Offline (Sin nube ni cuentas externas)** | ✅ Todo en tu PC + contraseña local | ❌ Solo en la nube | ⚠️ Solo macOS |
| **Costo** | ✅ Gratis para usar | 💰 Pago mensual por usuario | 💰 Licencia paga |
| **Captura por Pasos + OCR nativo de Windows** | ✅ OCR offline integrado | ✅ OCR en la nube | ❌ Solo video |
| **Fotos reales de máquina + Punto de Zoom** | ✅ Integrado | ❌ Pensado solo para web/software | ❌ |
| **Video continuo + Auto-Zoom al puntero** | ✅ Estudio Full HD 1080p | ❌ | ✅ |
| **Grabación de voz, recorte (`Supr`) y Deshacer (`Ctrl+Z`)** | ✅ Sincronización paso a paso | ❌ | ⚠️ Básico |
| **Formatos de exportación** | PDF A4, Video (`.mp4`/`.webm`), HTML único, Markdown, `.sop.json` | Web / PDF Pro | Video |

---

## Descarga e Instalación (Windows 10 / 11 — 64 bits)

1. Ingresá a **[Releases (Última Versión)](https://github.com/MiqueasSilva/Procedia/releases/latest)**.
2. Descargá la opción que prefieras:
   - **`ProcediaStudio_2.0.0_x64-setup.exe`** *(Recomendado)*: Instalador clásico de Windows con acceso directo e instalación automática de WebView2 si hace falta.
   - **`ProcediaStudio_2.0.0_Portable.exe`**: Ejecutable portátil en un solo archivo sin instalación.
3. Ejecutalo y definí tu **contraseña local inicial** (guardada exclusivamente en tu Windows con SHA-256 + sal única).

> **Nota sobre Windows Defender SmartScreen:** Al ser un software independiente sin certificado comercial pago, la primera vez que lo abras Windows puede mostrar *"Windows protegió su PC"*. Hacé clic en **«Más información» → «Ejecutar de todas formas»** o verificá la integridad del archivo con las firmas SHA-256 oficiales de abajo.

### Verificación SHA-256 (`v2.0.0`)

Podés comprobar en PowerShell con `Get-FileHash <archivo> -Algorithm SHA256` que el archivo no fue modificado:

| Archivo | SHA-256 |
|---|---|
| `ProcediaStudio_2.0.0_x64-setup.exe` | `ECD6C243441FC98EAEBFA89B49B79A50AE72E1124FA1A3AE26830BECC454B198` |
| `ProcediaStudio_2.0.0_Portable.exe` | `D7D411B67BE8C8C51FAD1F34E39BAE201B13AAFAAEF14478F537D839415398F4` |

---

## Guía Rápida de Uso

### 1. Organización por Proyectos y Filtros
- Creá **Carpetas de Proyectos** con código, nombre, cliente/sector y color identificador.
- Filtrá instructivos y videos por **texto**, **tipo** (`Instructivos SOP`, `Videos`, `Con Audio`) o **fechas** (`Hoy`, `Últimos 7 días`, `Este mes` o rango personalizado).

### 2. Tres modos de creación
| Modo | Ideal para... | Qué hace automáticamente |
|---|---|---|
| **Captura por Pasos (SOP)** | Documentar software (PLC, HMI, SCADA, ERP, Web) | Captura en cada clic o `Enter`, lee el botón con **OCR nativo de Windows**, redacta el título y opcionalmente graba tu voz. |
| **Video + Foco de Puntero** | Mostrar flujos continuos en pantalla | Graba video en alta definición registrando coordenadas y clics del puntero para aplicar **auto-zoom suave**. |
| **Manual con Fotos Reales** | Tableros eléctricos, borneras o maquinaria física | Permite subir fotografías reales desde la PC y elegir un **Punto de Zoom** opcional sobre un detalle concreto. |

### 3. Edición, Audio, Video y Paseo Interactivo
- **Anotaciones y privacidad:** Dibujá flechas, recuadros, insignias numeradas, **desenfoque** para ocultar contraseñas/IPs y bloques de Nota Técnica, Advertencia de Seguridad o Prerrequisito.
- **Estudio de Video y Audio (1080p):** Si grabaste voz, al exportar en video se abre el estudio interno para dividir silencios con **«Cortar en cabezal»**, eliminar segmentos con la tecla **`Supr`** y deshacer con **`Ctrl + Z`**. Si no grabaste audio, el video se exporta directamente hacia afuera.
- **Paseo Interactivo:** Tocá **«Paseo Interactivo»** en la barra superior para recorrer el programa guiado en vivo sobre cada botón real.

### 4. Atajos globales durante la grabación
- `Ctrl + Shift + S` — Captura manual de paso.
- `Ctrl + Shift + P` — Pausar / reanudar grabación y micrófono.
- `Ctrl + Shift + X` — Detener grabación y volver al editor.

### 5. Exportación y envío directo
- Exportá a **PDF A4 institucional** (con logotipo propio), **Video `.mp4`/`.webm` Full HD**, **HTML autocontenido**, **Markdown + `./assets`** o respaldo editable **`.sop.json`**.
- Botones integrados para preparar y enviar el PDF o Video por **WhatsApp Web** o **Outlook**.

---

## Copyright y Autoría

**© 2026 MS · Miqueas Silva** — Todos los derechos reservados.  
Consultá [LICENSE](LICENSE) para más detalles.
