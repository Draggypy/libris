<div align="center">

<img src="./assets/libris-logo-512.png" alt="Libris Habits Logo" width="104" height="104" />

# Libris Habits

**Tu disciplina diaria, medida con precisión.**  
*Hábitos · Métricas · IA Offline (Liri) · 100% Local-First*

[![Descargar APK](https://img.shields.io/badge/Android-Descargar%20APK%20(v1.2.0)-0A0A0A?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Draggypy/libris-habits/releases/latest/download/Libris-Habits-v1.2.0-preview.apk)
[![Ver Releases](https://img.shields.io/badge/GitHub-Ver%20Releases-1A1A1A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Draggypy/libris-habits/releases/latest)
[![Privacidad](https://img.shields.io/badge/Privacidad-100%25%20Offline-303030?style=for-the-badge)](#privacidad-y-arquitectura-local-first)

</div>

---

## ¿Qué es Libris Habits?

**Libris Habits** es una aplicación minimalista y monocromática para Android diseñada para construir y medir tu constancia diaria sin ruido visual, sin cuentas obligatorias y sin depender de la nube.

Tus datos viven en tu dispositivo. Vos tenés el control total.

### Vista previa

<div align="center">
  <img src="./assets/captura-inicio.png" alt="Pantalla de Inicio — Hábitos Diarios" width="23%" />
  <img src="./assets/captura-metricas.png" alt="Métricas de Rendimiento — Billetera" width="23%" />
  <img src="./assets/captura-lineas-6m.png" alt="Tendencias Históricas — 4S a 2A" width="23%" />
  <img src="./assets/captura-liri.png" alt="Diagnóstico Contextual de Liri" width="23%" />
</div>

---

## Características principales

- **Diseño Monocromático sin distracciones:** Modo oscuro y modo claro pensados para enfocarte en ejecutar, no en jugar con colores.
- **Seguimiento diario inteligente:** Creá hábitos diarios o elegí días específicos de la semana (lunes a domingo), editalos o archivalos cuando quieras sin perder historial.
- **Calendario mensual navegable:** Visualizá tu constancia día por día y tocá cualquier fecha para revisar el detalle exacto de lo que completaste.
- **Métricas de rendimiento (Billetera + Series temporales):** Porcentaje mensual real por hábito, comparación contra el mes anterior y gráficos de tendencia (`4S`, `8S`, `6M`, `12M`, `2A`).
- **Liri (IA Local / Offline):** Diagnóstico contextual por hábito y general que corre 100% en tu dispositivo, sin enviar tus datos a ningún servidor externo.
- **Condecoraciones:** Reconocimientos automáticos por rachas y hitos de constancia.
- **Recordatorios locales y backups `.json`:** Exportá e importá tu historial completo cuando cambies de teléfono.

---

## Instalación en Android (APK Oficial)

> **Importante:** Este repositorio distribuye únicamente los instaladores oficiales (`.apk`) verificados de **Libris Habits**. El código fuente es privado.

1. **[Descargá el APK directo acá (`Libris-Habits-v1.2.0-preview.apk`)](https://github.com/Draggypy/libris-habits/releases/latest/download/Libris-Habits-v1.2.0-preview.apk)** o entrá a la pestaña **[Releases](https://github.com/Draggypy/libris-habits/releases/latest)**.
2. Abrí el archivo descargado desde tu teléfono Android.
3. Si Android te pide permiso la primera vez, activá **"Permitir desde esta fuente"** (o *"Instalar aplicaciones desconocidas"* para tu navegador/gestor de archivos).
4. Tocá **Instalar** y abrí **Libris Habits**.

*(Opcional)* Podés verificar la integridad del APK comparando el hash **SHA-256** publicado en `SHA256SUMS.txt` dentro de cada Release.

---

## Guía rápida de uso

Libris incluye una bienvenida interactiva al abrirla por primera vez. Si querés ir directo al grano:

| Sección | Cómo se usa |
|---|---|
| **Home** | Tocá el círculo a la derecha de cada hábito para marcarlo como completado hoy. Mantené presionado un hábito si querés eliminarlo definitivamente, o usá los íconos para **editar** o **archivar**. |
| **Add (+)** | Creá un hábito nuevo eligiendo nombre, ícono y los días de la semana en los que te toca cumplirlo. |
| **Insights** | Deslizá horizontalmente en la tarjeta de métricas para alternar entre la **billetera del mes** y los **gráficos de tendencia**. Tocá **Ver Calendario** para revisar cualquier mes y **Diagnóstico Contextual** para abrir el reporte de **Liri**. |
| **Settings** | Activá tu recordatorio diario, **exportá/importá backups `.json`**, restaurá hábitos archivados o gestioná tu licencia **Libris Pro**. |

---

## Gratis vs. Libris Pro *(Próximamente)*

| Función | Libris Gratis | Libris Pro |
|---|:---:|:---:|
| Hábitos diarios y programación por días | ✅ | ✅ |
| Modo oscuro y claro monocromático | ✅ | ✅ |
| Mini calendario semanal + Calendario mensual | ✅ | ✅ |
| Recordatorios locales + Exportar / Importar `.json` | ✅ | ✅ |
| Rendimiento del mes actual | ✅ | ✅ |
| **Métricas avanzadas y tendencias (`4S`, `8S`, `6M`, `12M`, `2A`)** | — | ✅ |
| **Diagnóstico completo de Liri (IA Local / Offline)** | — | ✅ |
| **Contextos avanzados y futuras funciones Pro** | — | ✅ |

> **Planes previstos:** **$3.99 USD / mes** · **$39.99 USD / año** *(ahorrás 2 meses)*.  
> Activación mediante clave de licencia directa en la app, sin crear cuentas ni perder tu privacidad local-first.

---

## Privacidad y arquitectura Local-First

- **Sin cuentas obligatorias.**
- **Sin anuncios ni rastreadores.**
- **Sin servidores externos guardando tu vida diaria:** todos tus hábitos e historial permanecen almacenados localmente en tu teléfono.
- Podés llevarte tus datos cuando quieras en formato `.json` desde **Settings → Exportar**.

---

## Soporte y feedback

¿Encontraste un bug o tenés una sugerencia para mejorar Libris?  
Abrí un **[Issue](https://github.com/Draggypy/libris-habits/issues)** en este repositorio indicando tu modelo de teléfono, versión de Android y los pasos para reproducirlo.

---

## Créditos y Licencia

Creado y diseñado por **Gianni Escandriolo**.  
© 2026 Gianni Escandriolo · Todos los derechos reservados.

*El instalador oficial se distribuye de forma gratuita para uso personal. Queda prohibida la redistribución modificada o ingeniería inversa sin autorización del autor.*
