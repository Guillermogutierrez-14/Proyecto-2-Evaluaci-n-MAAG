# Proyecto-2-Evaluación-MAAG
# Nombre del proyecto MAAG

El proyecto se llama MAAG, que son nuestras iniciales y también significa Monitorización y Automatización de Auditoría Gestionada.

## Objetivo general
Desarrollar un sistema en Linux que **automatice la auditoría básica y la gestión de seguridad**, incluyendo monitorización de red, verificación de integridad y copias de seguridad cifradas, con visualización mediante dashboard web. 

## Objetivos específicos
MAAG es un sistema que:
- Realiza **escaneos de red** (puertos/dispositivos) para detectar posibles riesgos.
- Comprueba si **archivos importantes han sido modificados** (integridad).
- Ejecuta **copias de seguridad automáticas** y las guarda **cifradas**.
- Muestra el estado en una **interfaz web (Node.js)** para visualizar la información de forma clara. 

## Herramientas y tecnologías

- **SO**: Ubuntu 24.04 LTS o Debian 12 (VM) 
- **Auditoría/Red**: `nmap`
- **Criptografía**: `gnupg (gpg)` y `openssl` 
- **Automatización**: `cron` (tareas programadas) + scripts `bash`  
- **Interfaz/Dashboard**: `nodejs` + `npm` 
- **Acceso remoto**: `OpenSSH` 
- **Editor**: Cursor (con IA)  
- **Control de versiones**: Git + GitHub (gestión centralizada) 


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
- **Marcos** — Jefe de equipo (coordinación y seguimiento del entorno Linux).
- **Guillermo** — Responsable GitHub (repositorio, ramas, PRs y mantenimiento técnico). 
- **Andrés** — Responsable documentación (versiones, licencias y documentación técnica).  
- **Álvaro** — Apoyo/Desarrollo (scripts, pruebas y validaciones).  
