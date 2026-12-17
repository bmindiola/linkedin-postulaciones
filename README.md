# Postulaciones en LinkedIn con Codex

Busca ofertas en Empleos y publicaciones, adapta tu CV a cada puesto y registra tus postulaciones en Google Sheets. La skill usa instrucciones en inglés y responde en español por defecto.

## Instalación con un mensaje

Copia este bloque en Codex con acceso a internet y archivos locales. Puedes adjuntar tus CV al mismo mensaje. Si Google te pide permisos, conecta tu cuenta de Drive con acceso de edición a Sheets.

```text
Usa $skill-installer para instalar https://github.com/bmindiola/linkedin-postulaciones/tree/main/skills/linkedin-postulaciones. Si ya está instalada, verifica la versión sin sobrescribir cambios locales. Lee SKILL.md y references/setup.md directamente y completa la configuración en este mismo chat. Crea o reutiliza en mi Google Drive privado las carpetas de CV y postulaciones y el Google Sheet Job Tracker. Importa los CV adjuntos si los hay, arma mi perfil con datos verificables y dame los enlaces a la carpeta para subir CV y al registro. No busques vacantes ni envíes solicitudes ni correos.
```

## Qué encontrarás en tu cuenta

Dentro de **LinkedIn - Job Search** se guardan tus archivos privados.

- **01 - Master CVs** conserva los originales. Si los subes después de instalar, la skill los revisará al siguiente uso.
- **02 - Applications** guarda las versiones adaptadas por puesto.
- **Job Tracker** contiene las pestañas Applications, Profile y CVs. Revisa los datos de tu perfil y añade tus postulaciones previas para evitar duplicados.

La ventana inicial es de 14 días y se evita repetir empresa. Puedes cambiar ambas reglas. Si te falta conectar Google, hazlo y pide a Codex que retome la configuración. Si la skill no aparece en un chat nuevo, reinicia Codex.

## Primer uso

Para consultar LinkedIn necesitas una sesión propia en Chrome y acceso al navegador desde Codex. También puedes pegar una oferta en el chat.

> $linkedin-postulaciones Actualiza mi perfil con los CV de Drive. Compara hasta cinco vacantes compatibles con mi experiencia y ubicación. Muéstrame enlaces y requisitos pendientes, sin enviar nada.

> $linkedin-postulaciones Adapta mi CV a la segunda oferta, guarda una copia en Drive y registra el borrador. No lo envíes.

Para enviar, indica la oferta o el límite del lote y los canales autorizados. Las solicitudes inciertas quedan pendientes de verificación. No hay seguimiento automático en segundo plano.

## Privacidad

No subas CV, credenciales, historiales ni enlaces privados a este repositorio o sus incidencias. Inicia sesión directamente en cada servicio. La instalación no concede permisos para postularte.
