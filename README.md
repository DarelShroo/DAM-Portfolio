# DAM-Portfolio

Proyectos y ejercicios del ciclo formativo de Desarrollo de Aplicaciones Multiplataforma (DAM, 2020-2022).

Cada carpeta es un **subproyecto independiente**: conserva sus propias dependencias, configuración, recursos e instrucciones de ejecución. No hay un build común; entra en la carpeta del subproyecto y sigue su README.

## Contenido

### Coursework

| Proyecto | Tecnologías | Commits | Periodo | Repositorio original |
|---|---|---:|---|---|
| [Desarrollo de Aplicaciones Multiplataforma — trabajos del ciclo](Coursework/Desarrollo-de-Aplicaciones-Multiplataformas/) | Java (proyecto IntelliJ, sin Maven), SQL, PL/SQL, PSeInt, PHP | 31 | 2020-10 → 2022-03 | `Desarrollo-de-Aplicaciones-Multiplataformas` |

### Java

| Proyecto | Tecnologías | Commits | Periodo | Repositorio original |
|---|---|---:|---|---|
| [Hundir la flota](Java/hundirLaFlota/) | Java (sin sistema de build) | 5 | 2022-01 → 2023-01 | `hundirLaFlota` |
| [GsonSample](Java/GsonSample/) | Java 11, Maven, Gson | 3 | 2021-10 → 2021-10 | `GsonSample` |

### JavaFX

| Proyecto | Tecnologías | Commits | Periodo | Repositorio original |
|---|---|---:|---|---|
| [AdivinApp](JavaFX/AdivinApp/) | Java 11, JavaFX, Maven | 4 | 2021-10 → 2021-10 | `AdivinApp` |
| [Buscar y reemplazar](JavaFX/BuscarYreemplazar/) | Java 11, JavaFX, Maven | 6 | 2021-10 → 2021-10 | `BuscarYreemplazar` |
| [Calculadora de números complejos](JavaFX/CalculadoraCompleja/) | Java 11, JavaFX, Maven | 11 | 2021-10 → 2021-10 | `CalculadoraCompleja` |
| [Calculadora FXML](JavaFX/calculadoraFXML/) | Java 11, JavaFX/FXML, Maven | 4 | 2021-11 → 2021-11 | `calculadoraFXML` |
| [CambioDivisa](JavaFX/CambioDivisa/) | Java 11, JavaFX, Maven | 13 | 2021-10 → 2021-10 | `CambioDivisa` |
| [IMC](JavaFX/IMC/) | Java 11, JavaFX, Maven | 5 | 2021-10 → 2021-10 | `IMC` |
| [Enviar email](JavaFX/enviarMail/) | Java 11, JavaFX, Maven, Commons Email | 1 | 2021-11 → 2021-11 | `enviarMail` |
| [Proyecto Ficheros (Acceso a Datos)](JavaFX/FicherosJavaInterfaces/) | Java, JavaFX, Maven, JDOM, JUnit 5 | 2 | 2022-01 → 2022-01 | `FicherosJavaInterfaces` |
| [allEvents](JavaFX/allEvents/) | Java, JavaFX/FXML, Maven, JUnit 5 | 1 | 2021-11 → 2021-11 | `allEvents` |
| [Login](JavaFX/Login/) | Java 11, JavaFX, Maven, Commons Codec | 8 | 2021-10 → 2021-11 | `Login` |
| [Apuntes de JavaFX](JavaFX/apuntes_JavaFX/) | Java, JavaFX/FXML, Maven | 1 | 2022-06 → 2022-06 | `apuntes_JavaFX` |

### Databases

| Proyecto | Tecnologías | Commits | Periodo | Repositorio original |
|---|---|---:|---|---|
| [Proyecto-JDBC](Databases/Proyecto-JDBC/) | Java 11, Maven, JDBC (MySQL, SQL Server, MS Access/UCanAccess) | 25 | 2021-10 → 2021-11 | `Proyecto-JDBC` |
| [PDO-PHP](Databases/PDO-PHP/) | PHP, PDO, MySQL | 5 | 2021-10 → 2021-10 | `PDO-PHP` |
| [FaunaDB-Java](Databases/FaunaDB-Java/) | Java, Maven, FaunaDB Java driver | 2 | 2022-05 → 2022-05 | `FaunaDB-Java` |

### CSharp

| Proyecto | Tecnologías | Commits | Periodo | Repositorio original |
|---|---|---:|---|---|
| [C# y SQL (ADO.NET)](CSharp/Csharp-y-SQL/) | .NET Framework 4.7.2, Windows Forms, MySql.Data / MySqlConnector (NuGet) | 1 | 2022-02 → 2022-02 | `Csharp-y-SQL` |
| [C# — manejo de ficheros](CSharp/Csharp-Ficheros/) | .NET Framework 4.7.2, Windows Forms | 1 | 2022-02 → 2022-02 | `Csharp-Ficheros` |

### Final-Project

| Proyecto | Tecnologías | Commits | Periodo | Repositorio original |
|---|---|---:|---|---|
| [Proyecto final DAM — AguloRA (documentación y variante Firebase)](Final-Project/ProyectoDAM-AguloRA/) | Unity (C#), Firebase, Mapbox, EasyAR | 2 | 2022-06 → 2022-06 | `ProyectoDAM` |

## Historial

Este repositorio se creó reuniendo repositorios independientes **sin perder su historial**: cada proyecto se movió a su carpeta con `git filter-repo --to-subdirectory-filter` y se integró con un *merge* (`--allow-unrelated-histories`). Se conservan todos los commits, autores, fechas y mensajes originales.

Para ver la historia de un proyecto concreto:

```bash
git log -- <carpeta-del-proyecto>/
```

Solo se eliminaron del historial artefactos regenerables (carpetas de compilación, cachés, dependencias descargables) y, en su caso, secretos. El detalle está en el informe de la reorganización.
