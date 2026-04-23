# Reporte de Auditoría: Implementación de HIDS y Monitoreo de Integridad (FIM)

## 🛡️ Descripción del Proyecto
Implementación y despliegue de **Open Source Tripwire** como sistema de detección de intrusos basado en host (HIDS) en un entorno de infraestructura crítica sobre Kali Linux. El objetivo principal fue establecer una línea base de integridad (System Baseline) y configurar políticas de detección para identificar cambios no autorizados en el sistema de archivos.

## 🛠️ Tecnologías Utilizadas
* **HIDS:** Open Source Tripwire 2.4.3.7
* **OS:** Kali Linux (Debian-based)
* **Seguridad:** Cifrado de políticas (Site/Local Keys), Hash de archivos (FIM)

## 📊 Metodología y Resultados
Durante la fase de auditoría, se ejecutó un escaneo profundo sobre la estructura del sistema, arrojando los siguientes resultados reflejados en el reporte final:

### 1. Establecimiento de Línea Base
* **Objetos Escaneados:** 260,558
* **Protección Criptográfica:** Firma de políticas y archivos de configuración mediante llaves locales para garantizar que el motor de auditoría no sea comprometido.

### 2. Detección de Hallazgos (Violaciones de Integridad)
El sistema identificó anomalías críticas en directorios de alta sensibilidad:
* **Binarios del Sistema (/usr/bin):** Identificación de artefactos no autorizados (`hidden_tool`, `malware_script`).
* **Configuraciones de Red (/etc):** Detección de modificaciones en interfaces de red y archivos de configuración (`backdoor.conf`).
* **Control de Seguridad:** Alerta de integridad sobre el archivo de usuarios y contraseñas (`/etc/passwd`).

## 📸 Evidencia de Auditoría
*Figura 1: Resumen de reglas (Rule Summary) mostrando las violaciones detectadas en tiempo real.*

## 📁 Archivos de Configuración
* `/etc/tripwire/tw.pol` - Definición de políticas de integridad.
* `/var/lib/tripwire/` - Base de datos de hashes del sistema.

## 🏁 Conclusión
La implementación de este sistema permite una respuesta inmediata ante incidentes, asegurando que cualquier desviación de la configuración original sea reportada y analizada, cumpliendo con los estándares de control de integridad requeridos en entornos de seguridad profesional.
