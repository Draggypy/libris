# Política de Seguridad y Arquitectura Defensiva — Libris Habits

**Libris Habits** está diseñada bajo un modelo **Local-First** (cero cuentas, cero servidores propios, cero rastreadores) e implementa controles técnicos de endurecimiento alineados con **OWASP MASVS-L2** (*Storage, Network, Code y Resilience*), **ISO/IEC 27001 (Anexo A.8.25 – A.8.28)** e **ISO/IEC 27034** (*Application Security*).

> *Nota de transparencia:* Esta alineación refleja prácticas de ingeniería de seguridad aplicadas en el ciclo de compilación y empaquetado de la aplicación; no constituye una certificación formal auditada por un organismo externo acreditado.

---

## Controles de seguridad implementados (`v1.3.4+`)

| Dominio | Estándar de referencia | Controles activos en Release |
|---|---|---|
| **Integridad y anti-tampering** | OWASP MASVS-RESILIENCE · ISO 27001 A.8.28 | Verificación en tiempo de ejecución de la firma criptográfica oficial fijada en código (SHA-256) y detección de depuradores/flags `FLAG_DEBUGGABLE`. Las compilaciones re-empaquetadas o alteradas abortan el arranque. |
| **Protección de código y binarios** | OWASP MASVS-RESILIENCE · ISO 27034 | Compilación nativa con **R8 Full Mode** (`minifyEnabled`, `shrinkResources`, repackaging de clases, eliminación de logs y metadatos de origen) + ofuscación de múltiples capas sobre el bundle web (aplanamiento de flujo de control, cifrado RC4 de cadenas, inyección de código muerto y autodefensa) + **CSP estricta** y `WebView` sin depuración remota. |
| **Cadena de suministro y actualizaciones** | ISO 27001 A.8.25 · A.8.27 | Firma persistente **APK Signature Scheme v2/v3** desde GitHub Actions con llaves cifradas en secretos, publicación de `SHA256SUMS.txt` en cada Release, y validación previa de `packageName` + certificado oficial en el actualizador in-app antes de invocar al instalador de Android. |
| **Red y transporte** | OWASP MASVS-NETWORK | `usesCleartextTraffic="false"` y `network_security_config.xml` restringido exclusivamente a HTTPS y certificados raíz del sistema (bloquea certificados MITM instalados por usuario). La única salida de red opcional es `https://api.github.com` para comprobar actualizaciones. |
| **Almacenamiento y privacidad** | OWASP MASVS-STORAGE | Arquitectura **100% offline**, `allowBackup="false"` y `fullBackupContent="false"` para evitar extracción vía ADB backup. Exportación/importación únicamente bajo acción explícita del usuario en JSON. |

---

## Verificación oficial del instalador (`.apk`)

Antes de instalar, podés validar la integridad y autenticidad del instalador oficial:

1. **Verificar hash del archivo (`SHA-256`):**
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```
2. **Verificar firma oficial de Libris Habits (`apksigner`):**
   ```bash
   apksigner verify --print-certs Libris-Habits-v1.3.4.apk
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
