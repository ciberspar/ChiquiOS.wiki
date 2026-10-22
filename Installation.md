# 🚀 Guía Completa de Instalación y Arranque de chiquiOS

Esta guía detalla el proceso completo para obtener, configurar y arrancar **chiquiOS** en diferentes entornos, ya sea virtualizado en UTM/QEMU o en hardware real.

---

## 📥 Paso 1: Obtener la ISO

Tienes dos formas de conseguir la imagen de disco de chiquiOS:

1. **Compilación Automática (Recomendado)**:
   * El repositorio cuenta con un pipeline de **GitHub Actions** (`build.yml`) que compila automáticamente las ediciones **CLI** y **Desktop** para las arquitecturas `amd64`, `arm64` e `i386`.
   * Dirígete a la pestaña **Actions** de tu repositorio en GitHub, entra a la última ejecución exitosa y descarga el artefacto correspondiente (por ejemplo, `chiquiOS-cli-i386-iso`).

2. **Compilación Local**:
   * Clona el repositorio y ejecuta las herramientas de empaquetado basadas en `debootstrap` y `grub-mkimage` para generar tus propias isos personalizadas.

---

## 💻 Paso 2: Configuración y Arranque en Máquinas Virtuales (UTM / QEMU)

chiquiOS está diseñado para ofrecer una compatibilidad híbrida perfecta entre pantallas gráficas y consolas de texto. Si utilizas **UTM**:

### Para arquitecturas x86 / i386 (BIOS Heredado / SeaBIOS):
1. Crea una nueva máquina virtual en UTM seleccionando **Virtualize** -> **Other** (o Linux).
2. Asigna al menos **1 GB de RAM** y el almacenamiento virtual necesario.
3. En la configuración de la unidad de CD/DVD, selecciona el archivo `.iso` descargado de chiquiOS (`chiquiOS-cli-i386.iso` o `amd64`).
4. **Importante**: Asegúrate de que el sistema de arranque esté configurado en modo **BIOS** (SeaBIOS), ya que chiquiOS utiliza un sector de arranque El Torito optimizado para este entorno.
5. Inicia la máquina virtual. Verás el menú de GRUB adaptado en modo de texto/consola limpia, libre de corrupción de caracteres.

### Para arquitectura ARM64 (UEFI Puro):
1. Crea una máquina virtual ARM64 en UTM.
2. Selecciona la imagen ISO correspondiente a `arm64`.
3. Inicia la máquina bajo el estándar UEFI nativo.

---

## 🔌 Paso 3: Grabación y Uso en Hardware Real (PC Física)

Si deseas probar chiquiOS en una computadora física:

1. Conecta un pendrive USB vacío a tu equipo principal.
2. Graba la imagen ISO utilizando herramientas seguras como **Ventoy**, **BalenaEtcher** o directamente desde la terminal de Linux mediante `dd`:
   ```bash
   sudo dd if=chiquiOS-cli-amd64.iso of=/dev/sdX bs=4M status=progress && sync

🛠️ Paso 4: Opciones en el Menú de GRUB
Al arrancar cualquier medio de chiquiOS, el menú de GRUB te ofrecerá las siguientes alternativas:
 Modo Normal (Pantalla y Serial):
 Carga el sistema enrutando la salida tanto a la pantalla principal (⁠tty0⁠) como al puerto serie (⁠ttyS0⁠ a 115200 baudios), ideal para depuración avanzada.
 Modo Seguro / Texto Compatible (⁠nomodeset⁠):
 Inicia aplicando el parámetro ⁠nomodeset⁠, diseñado específicamente para evitar pantallas negras o fallos de sincronización en tarjetas gráficas antiguas o controladores incompatibles.