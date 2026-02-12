# Proyecto-2-Evaluación-MAAG
# Nombre del proyecto MAAG

El proyecto se llama MAAG, que son nuestras iniciales y también significa Monitorización y Automatización de Auditoría Gestionada.

## Objetivo general
Desarrollar un sistema en Linux que **automatice la auditoría básica y la gestión de seguridad**, incluyendo monitorización de red, verificación de integridad y copias de seguridad cifradas, con visualización mediante dashboard web. :contentReference[oaicite:3]{index=3}

## Objetivos específicos
MAAG es un sistema que:
- Realiza **escaneos de red** (puertos/dispositivos) para detectar posibles riesgos.
- Comprueba si **archivos importantes han sido modificados** (integridad).
- Ejecuta **copias de seguridad automáticas** y las guarda **cifradas**.
- Muestra el estado en una **interfaz web (Node.js)** para visualizar la información de forma clara. :contentReference[oaicite:2]{index=2}

## Herramientas y tecnologías

- **SO**: Ubuntu 24.04 LTS o Debian 12 (VM) :contentReference[oaicite:7]{index=7}  
- **Auditoría/Red**: `nmap` :contentReference[oaicite:8]{index=8}  
- **Criptografía**: `gnupg (gpg)` y `openssl` :contentReference[oaicite:9]{index=9}  
- **Automatización**: `cron` (tareas programadas) + scripts `bash` :contentReference[oaicite:10]{index=10}  
- **Interfaz/Dashboard**: `nodejs` + `npm` :contentReference[oaicite:11]{index=11}  
- **Acceso remoto**: `OpenSSH` :contentReference[oaicite:12]{index=12}  
- **Editor**: Cursor (con IA) :contentReference[oaicite:13]{index=13}  
- **Control de versiones**: Git + GitHub (gestión centralizada) :contentReference[oaicite:14]{index=14}  


## Documentación
- Primer seguimiento: `docs/primer_seguimiento_12-02-2026.pdf`
- Capturas herramientas/licencias: `docs/capturas/`

## Estructura del repositorio
- `docs/` documentación
- `src/` código (pendiente / en desarrollo)
- `assets/` recursos 

## Flujo de trabajo (Git)
Ramas recomendadas:
- `main`: versión estable / entregas
- `develop`: integración
- `feature/<nombre>`: desarrollo de funcionalidad
- `fix/<nombre>`: correcciones puntuales


## Equipo y roles
- **Marcos** — Jefe de equipo (coordinación y seguimiento del entorno Linux). :contentReference[oaicite:16]{index=16}  
- **Guillermo** — Responsable GitHub (repositorio, ramas, PRs y mantenimiento técnico). :contentReference[oaicite:17]{index=17}  
- **Andrés** — Responsable documentación (versiones, licencias y documentación técnica). :contentReference[oaicite:18]{index=18}  
- **Álvaro** — Apoyo/Desarrollo (scripts, pruebas y validaciones). :contentReference[oaicite:19]{index=19}  
