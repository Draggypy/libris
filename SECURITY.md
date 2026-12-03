# Política de Seguridad y Arquitectura Defensiva — Libris Habits

**Libris Habits** está diseñada bajo un modelo **Local-First** (cero cuentas, cero servidores propios, cero rastreadores) e implementa controles técnicos de endurecimiento alineados con **OWASP MASVS-L2** (*Storage, Network, Platform, Code y Resilience*), **ISO/IEC 27001 (Anexo A.8.25 – A.8.28)** e **ISO/IEC 27034** (*Application Security*).

> *Nota de transparencia:* Esta alineación refleja prácticas de ingeniería de seguridad verificadas en cada compilación oficial; no constituye una certificación formal auditada por un organismo externo acreditado.

---

## Controles de seguridad implementados (`v1.0.0-beta+`)

| Dominio | Estándar de referencia | Controles activos en Release |
|---|---|---|
| **Integridad nativa y anti-tampering** | OWASP MASVS-RESILIENCE · ISO 27001 A.8.28 | Verificación dual (**Java + librería nativa C++ JNI `liblibrisguard.so`**) de la firma criptográfica oficial fijada, verificación **SHA-256 en tiempo de ejecución** de `index.html`, `js/app.js` y `css/style.css`, detección de `FLAG_DEBUGGABLE`, `TracerPid` y entornos instrumentados (`Frida`/`Xposed`) en producción. |
| **Protección de código y binarios** | OWASP MASVS-RESILIENCE · ISO 27034 | **R8 Full Mode** (`minifyEnabled`, `shrinkResources`, repackaging en `Lo/`, eliminación de `android.util.Log`), librería C++ `stripped` con registro dinámico `JNI_OnLoad`, ofuscación web en **IIFE** (**0 funciones globales legibles**, RC4, control-flow flattening, remapeo opaco de eventos), y **CSP estricta sin `'unsafe-inline'` en `script-src`**. |
| **Superficie Android y WebView** | OWASP MASVS-PLATFORM | `WebView` sin depuración remota ni acceso a `file://`, `server.allowNavigation: []`, `FileProvider` restringido únicamente a caché, y protección del widget nativo contra broadcasts externos mediante nonce criptográfico de 128 bits (`SecureRandom`). |
| **Cadena de suministro y actualizaciones** | OWASP MASVS-CODE · ISO 27001 A.8.25–A.8.27 | `@capacitor/android 6.2.4` (**0 CVEs** en producción con auditoría bloqueante en CI), firma persistente **APK v2/v3**, `SHA256SUMS.txt` por lanzamiento y validación previa de `packageName` + certificado oficial en el actualizador in-app. |
| **Red y almacenamiento local** | OWASP MASVS-NETWORK · MASVS-STORAGE | `usesCleartextTraffic="false"`, `network_security_config.xml` (solo HTTPS + CAs raíz del sistema), `allowBackup="false"`, `data_extraction_rules.xml` (Android 12+), y validación estricta anti-XSS / anti-prototype-pollution en la importación de backups JSON. |

---

## Verificación oficial del instalador (`.apk`)

Antes de instalar, podés validar la integridad y autenticidad del instalador oficial:

1. **Verificar hash del archivo (`SHA-256`):**
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
2. **Verificar firma oficial de Libris Habits (`apksigner`):**
   ```bash
   apksigner verify --print-certs Libris-Habits-v1.0.0-beta.apk
   ```
   Huella oficial del certificado de firma (**SHA-256**):
   ```text
   91670479e57d00f7bb58a5da0902ca6ebda7641d9c301817fd3c2bf0f507e948
   ```

---

## Reporte responsable de vulnerabilidades

Si detectás una vulnerabilidad de seguridad o un fallo en los controles de integridad:
- Abrí un reporte en **[GitHub Issues](https://github.com/Draggypy/libris-habits/issues)** indicando versión de la app (`Settings → Versión`), modelo de dispositivo y versión de Android, sin incluir datos personales sensibles.
- Se revisará y corregirá en la siguiente actualización firmada.
