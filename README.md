# Validacion Automatica de Backups - Documentacion Operativa

Script principal: `backup-validation.ps1`

## Objetivo
Validar automaticamente que el backup del dia exista y cumpla tamano minimo esperado.

## Funcionamiento
1. Valida existencia de carpeta de backups.
2. Busca archivo del dia con patron `ExpectedPattern`.
3. Toma el mas reciente si hay multiples.
4. Evalua tamano minimo (`MinimumSizeMB`).
5. Registra resultado en log JSON.
6. Notifica por SMTP/Telegram si no cumple.

## Prerequisitos
- Windows Server 2019/2022
- Acceso a carpeta de backups
- SMTP y Telegram configurados

## Configuracion
- `BackupFolder`
- `ExpectedPattern` (ejemplo `backup-{0:yyyyMMdd}*.bak`)
- `MinimumSizeMB`
- `Notification.Mail.*`
- `Notification.Telegram.*`

## Variables de entorno
- `AUTOMATION_SMTP_PASSWORD`
- `AUTOMATION_TELEGRAM_BOT_TOKEN`
- `AUTOMATION_TELEGRAM_CHAT_ID`

## Como ejecutar

```powershell
cd C:\Users\Nabetse\Downloads\server\Aprendiendo-a-escribir-por-consola
.\backup-validation.ps1
```

## Programacion recomendada
- Trigger: diario luego de la ventana de backup
- Ejemplo: 30 minutos despues del job principal

## Resultado esperado
- Backup encontrado y valido: estado OK
- Sin backup o tamano insuficiente: alerta critica

## Seguridad
- Carpeta de backup con permisos restringidos
- Evitar exponer rutas sensibles en alertas publicas
- Mantener logs con retencion controlada
---
## ‍ Desarrollado por Isaac Esteban Haro Torres
**Ingeniero en Sistemas · Full Stack · Automatización · Data**
-  Email: zackharo1@gmail.com
-  WhatsApp: 098805517
-  GitHub: https://github.com/ieharo1
-  Portafolio: https://ieharo1.github.io/portafolio-isaac.haro/
---
##  Licencia
© 2026 Isaac Esteban Haro Torres - Todos los derechos reservados.
