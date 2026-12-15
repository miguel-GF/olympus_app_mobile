# Operación completa · Olympus app mobile

Cómo levantarlo, sus variables y secretos, servicios conectados y cómo publicarlo. Vigente al **14-dic-2026**.

> **Aquí no hay secretos.** Cada variable dice *dónde vive* su valor. Nunca pegues valores reales en este archivo.

## 1. Qué es

App Flutter (proyecto base) que se conecta directo a una base de datos.

**Tecnología:** Flutter 3.27.2 (según README).

## 2. Levantar en tu PC

**Sin `.fvmrc`.** El README indica Flutter 3.27.2. Antes de fijar una versión, confirmarla con el dueño (guía FVM, sección 1). Con la versión correcta:

```powershell
fvm flutter pub get
fvm flutter analyze
fvm flutter test
fvm flutter run
```

## 3. Variables de entorno y secretos

**`.env`:** `HOST`, `PORT`, `DBNAME`, `USER`, `PASSWORD` (**secreto**), `TIMEOUT`. Una app no debería llevar credenciales de base de datos: si se publica, mover el acceso a una API.

## 4. Servicios externos y accesos

| Servicio | Para qué |
|---|---|
| Base de datos | Datos |
| GitHub | Código (`miguel-GF/olympus_app_mobile`) |

## 5. Publicar

Sin publicación documentada.

## 6. Notas

- Los archivos reales `.env` / `.dev.vars` nunca se versionan; los respaldos `.zip` fechados y las bases locales tampoco.

