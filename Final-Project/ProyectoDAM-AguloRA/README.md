# Proyecto final DAM — AguloRA (documentación y variante Firebase)

Material del proyecto final del ciclo DAM: la app de realidad aumentada **AguloRA** (Unity). Esta carpeta contiene lo que **solo** existía en el antiguo repositorio `ProyectoDAM`:

- `Tareas/`: toda la documentación de ingeniería del proyecto (anteproyecto, ciclo de vida, ámbito, viabilidad económica y técnica, análisis de requisitos, DFD, entidad-relación, modelo transformado, casos de uso, documentación de la codificación) en `.odt` y `.pdf`, y la memoria `PROYECTO FINAL.odt`.
- `Agulo A-R.odp`: presentación del proyecto.
- `Recursos Proyecto/`: enlaces a los tutoriales usados.
- `AguloRA_Firebase_custom/`: variante del proyecto Unity integrada con Firebase (Assets, ProjectSettings).

El proyecto Unity principal sigue en su propio repositorio: [https://github.com/DarelShroo/AguloRA](https://github.com/DarelShroo/AguloRA).

**Tecnologías:** Unity (C#), Firebase, Mapbox, EasyAR

## Cómo ejecutarlo

Abrir `AguloRA_Firebase_custom/` con Unity Hub (Unity 2020.3.30f1). Unity regenerará `Library/`, `obj/` y los ficheros `.csproj`/`.sln`.
Para usar Firebase hay que añadir tu propio `google-services.json` (Android) en `Assets/StreamingAssets/` y regenerar la configuración con el *Firebase Unity SDK*.

## Notas

Durante la migración se excluyeron del historial: la caché de Unity (`Library/`, `obj/`, `Logs/`, `UserSettings/`), la build compilada (`Apk/`), los `.csproj`/`.sln` generados, la configuración de cliente de Firebase (`google-services*.json/.xml`) y el certificado de pruebas `WSATestCertificate.pfx`. Todo ello sigue disponible en la copia de seguridad completa del repositorio original.

## Origen

Migrado desde [https://github.com/DarelShroo/ProyectoDAM](https://github.com/DarelShroo/ProyectoDAM) conservando el historial completo (2 commits, 2022-06 → 2022-06).
