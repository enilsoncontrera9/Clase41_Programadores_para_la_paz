# Bitácora de cierre - Semana 9 - Clase 45

## Datos generales

Nombre: Enilson Contreras Prieto
Fecha: 20/06/2026
Entorno: GitHub Codespaces
Rama de trabajo: clase-45-cierre-git-integrador

## 1. Verificación de aplicación

Comando usado para levantar la aplicación:
`npm start` (o `npx pm2 start server.js --name app-semana9`)

Respuesta de /estado:
La aplicación respondió con estado activo y mensaje de disponibilidad.

Respuesta de /diagnostico:
Mostró el entorno de ejecución y confirmó la configuración del token sin revelar su valor.

Respuesta de /api/info:
Mostró la información del programa, la semana, la clase y el tema correspondiente.

## 2. Variables de entorno

¿Qué variables se usaron?
`PORT`, `APP_NAME`, `APP_ENV`, `REQUIRE_TELEGRAM` y `TELEGRAM_BOT_TOKEN`.

¿Por qué .env no debe subirse?
Porque puede contener credenciales, claves o información sensible que debe permanecer privada.

## 3. Seguridad operativa

¿Qué medidas de seguridad se aplicaron durante la semana?
Se protegió el archivo `.env`, se configuró `.gitignore`, se evitó mostrar credenciales y se aplicó el principio de exposición mínima.

## 4. Diagnóstico

¿Qué error simulado se trabajó durante la semana?
La ausencia de `TELEGRAM_BOT_TOKEN` cuando era requerido por la aplicación.

¿Cómo se corrigió?
Restaurando la variable en el archivo `.env` y reiniciando la aplicación.

## 5. Documentación

¿Qué documento explica el procedimiento de despliegue?
`PROCEDIMIENTO-DESPLIEGUE-CLASE44.md`.

## 6. Git

¿Qué aprendí sobre ramas?
Que permiten desarrollar cambios de forma independiente sin afectar la rama principal.

¿Qué aprendí sobre stash?
Que guarda cambios temporalmente para recuperarlos más adelante.

¿Qué aprendí sobre merge fast-forward?
Que integra una rama avanzando directamente el historial cuando no existen cambios paralelos.

¿Qué aprendí sobre merge no-fast-forward?
Que crea un commit de integración para dejar evidencia de la unión entre ramas.

¿Qué aprendí sobre conflictos?
Que ocurren cuando dos ramas modifican la misma parte de un archivo y deben resolverse manualmente.

## 7. Reflexión final

¿Qué fue lo más importante de la Semana 9?
Aprender a desplegar una aplicación Node.js, proteger información sensible, documentar correctamente el proyecto y utilizar Git para gestionar cambios y resolver conflictos de manera organizada.
