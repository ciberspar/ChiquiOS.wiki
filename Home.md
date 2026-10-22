# 🐢🍓 Bienvenido a chiquiOS Wiki

**chiquiOS** es un sistema operativo ligero, modular y multi-arquitectura basado en Debian Bookworm, diseñado desde cero para ser versátil, rápido y compatible tanto con hardware moderno como con equipos clásicos y entornos virtuales.

---

## 📦 Ediciones Disponibles

chiquiOS se distribuye en dos ediciones principales adaptadas a diferentes necesidades:

1. **CLI Edition**: Edición minimalista orientada a terminal, servidores, pruebas de red y sistemas embebidos de bajos recursos.
2. **Desktop Edition**: Edición completa equipada con entorno gráfico para una experiencia de escritorio ligera.

---

## 🌐 Arquitecturas Soportadas

Gracias a un pipeline automatizado impulsado por GitHub Actions, chiquiOS se compila de forma nativa para:
* **`amd64`** (x86_64 / 64 bits)
* **`i386`** (x86 / 32 bits tradicionales)
* **`arm64`** (AArch64 / ARM de 64 bits)

---

## 🚀 Características Principales

* **Arranque Híbrido Universal**: Compatible con pantallas gráficas (modo framebuffer) y consolas de texto estándar o puertos serie (ideal para depuración y virtualización limpia sin corrupción de caracteres).
* **Gestor de Paquetes Integrado (`bacusp`)**: Herramienta nativa (`/usr/local/bin/bacusp`) para la gestión rápida de paquetes y software personalizado.
* **Base Robusta**: Hereda la estabilidad y los repositorios oficiales de Debian Bookworm.
