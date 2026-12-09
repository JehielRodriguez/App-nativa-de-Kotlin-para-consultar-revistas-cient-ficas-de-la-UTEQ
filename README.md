# Journals Issues Pubs | Revistas científicas UTEQ

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=flat-square&logo=androidstudio&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-JSON-1565C0?style=flat-square)
![Volley](https://img.shields.io/badge/Networking-Volley-165F3D?style=flat-square)

Aplicación móvil nativa desarrollada en **Kotlin** con **Android Studio**, orientada a la consulta de revistas científicas de la Universidad Técnica Estatal de Quevedo (UTEQ). El proyecto consume un servicio web REST institucional y organiza su contenido en tres niveles: revistas, ediciones y publicaciones científicas. Desde la aplicación es posible consultar la información bibliográfica de los artículos y acceder a sus versiones en HTML o PDF cuando están disponibles.

## Contenido

- [Descripción del proyecto](#descripción-del-proyecto)
- [Revistas científicas](#revistas-científicas)
- [Funcionalidades](#funcionalidades)
- [Tecnologías utilizadas](#tecnologías-utilizadas)
- [Arquitectura y flujo de navegación](#arquitectura-y-flujo-de-navegación)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Desarrollo e implementación](#desarrollo-e-implementación)
- [Resultados de la aplicación](#resultados-de-la-aplicación)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Conclusión](#conclusión)

## Descripción del proyecto

El objetivo de Journals Issues Pubs es facilitar el acceso a las publicaciones académicas de la UTEQ desde dispositivos Android. En lugar de consultar cada portal por separado, el usuario puede navegar por las revistas disponibles, seleccionar una edición y acceder a sus artículos desde una interfaz centralizada.

El desarrollo integra modelos de datos en Kotlin, peticiones HTTP mediante Volley, procesamiento de respuestas JSON, actividades de Android, adaptadores para listas y vistas definidas en XML. Los datos se obtienen del servicio institucional; la aplicación funciona como cliente de consulta y no como sistema de edición de las publicaciones.

## Revistas científicas

| Revista | Sigla | Portal oficial |
| --- | --- | --- |
| Revista de Ciencias Sociales y Económicas | CSYE | [Consultar revista](https://revistas.uteq.edu.ec/index.php/csye) |
| Ciencia y Tecnología | CYT | [Consultar revista](https://revistas.uteq.edu.ec/index.php/cyt) |
| Revista InGenio | INGENIO | [Consultar revista](https://revistas.uteq.edu.ec/index.php/ingenio) |

## Funcionalidades

- Consulta de las tres revistas científicas de la UTEQ.
- Visualización del nombre, siglas, portada y descripción de cada revista.
- Navegación por las ediciones, con volumen, número, año, fecha de publicación y DOI.
- Consulta de artículos científicos con título, autores, sección y fecha, además de los datos de resumen y enlaces contemplados por el modelo de publicación.
- Acceso al contenido de los artículos en formato HTML mediante WebView.
- Descarga de archivos PDF mediante DownloadManager y apertura con un visor compatible del dispositivo.
- Actualización manual de los listados desde la interfaz.
- Validación de enlaces HTTPS del dominio institucional antes de su apertura o descarga, según las rutinas implementadas.

## Tecnologías utilizadas

| Tecnología / componente | Función |
| --- | --- |
| Kotlin | Lenguaje principal para la lógica y los modelos de datos. |
| Android Studio | Entorno de desarrollo del proyecto. |
| Android SDK / AppCompat | Actividades y componentes nativos de Android. |
| XML | Definición de interfaces, recursos y manifiesto. |
| Volley | Gestión de peticiones HTTP asíncronas al servicio REST. |
| `JSONObject` / `JSONArray` | Interpretación y transformación de las respuestas JSON. |
| Adaptadores de listas | Presentación de revistas, ediciones y publicaciones. |
| WebView | Visualización del contenido HTML de los artículos. |
| DownloadManager | Gestión de descargas de archivos PDF. |
| Gradle (Kotlin DSL) | Compilación y administración de dependencias. |

## Arquitectura y flujo de navegación

La aplicación separa los modelos de datos, la comunicación con el servicio web, la presentación y la gestión de enlaces. Esta organización permite reutilizar la capa de red en las distintas actividades y mantener independientes los modelos de revistas, ediciones y publicaciones.

```mermaid
flowchart TD
    A[RevistasActivity: revistas disponibles] -->|journal_id| B[IssuesActivity: ediciones]
    B -->|Identificador de edición| C[PubsActivity: artículos científicos]
    C -->|HTML| D[HtmlActivity: WebView]
    C -->|PDF| E[Enlaces: DownloadManager]
    A -.-> F[Api.kt: Volley]
    B -.-> F
    C -.-> F
    F --> G[Servicio REST UTEQ / JSON]
    D -.-> H[Validación de enlaces]
    E -.-> H
```

**URL base del servicio REST:**

```text
https://revistas.uteq.edu.ec/ws/
```

El flujo comienza en el listado de revistas. Al seleccionar una, se transmite su identificador a la actividad de ediciones; al seleccionar una edición, se consulta el listado de artículos correspondiente. Los enlaces disponibles permiten acceder a HTML o descargar el PDF. El servicio requiere conectividad a Internet.

## Estructura del proyecto

```text
Journals_Issues_Pubs/
│
├── .gradle/
├── .idea/
│
├── app/
│   ├── src/
│   │   ├── androidTest/
│   │   │   └── java/com/example/journals_issues_pubs/
│   │   │
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/
│   │   │   │       └── example/
│   │   │   │           └── journals_issues_pubs/
│   │   │   │               ├── models/
│   │   │   │               │   ├── Revista.kt
│   │   │   │               │   ├── Issue.kt
│   │   │   │               │   └── Publicacion.kt
│   │   │   │               ├── Api.kt
│   │   │   │               ├── Enlaces.kt
│   │   │   │               ├── HtmlActivity.kt
│   │   │   │               ├── IssueAdapter.kt
│   │   │   │               ├── IssuesActivity.kt
│   │   │   │               ├── MainActivity.kt
│   │   │   │               ├── Pantalla.kt
│   │   │   │               ├── PublicacionAdapter.kt
│   │   │   │               ├── PubsActivity.kt
│   │   │   │               ├── RevistaActivity.kt
│   │   │   │               ├── RevistaAdapter.kt
│   │   │   │               └── RevistasActivity.kt
│   │   │   │
│   │   │   ├── res/
│   │   │   │   ├── drawable/
│   │   │   │   ├── layout/
│   │   │   │   │   ├── activity_lista.xml
│   │   │   │   │   ├── activity_main.xml
│   │   │   │   │   ├── activity_styles.xml
│   │   │   │   │   ├── item_issue.xml
│   │   │   │   │   ├── item_pub.xml
│   │   │   │   │   └── item_revista.xml
│   │   │   │   ├── mipmap/
│   │   │   │   ├── values/
│   │   │   │   │   ├── colors.xml
│   │   │   │   │   ├── strings.xml
│   │   │   │   │   ├── styles.xml
│   │   │   │   │   └── themes.xml
│   │   │   │   ├── values-night/
│   │   │   │   │   └── themes.xml
│   │   │   │   └── xml/
│   │   │   │       ├── backup_rules.xml
│   │   │   │       └── data_extraction_rules.xml
│   │   │   │
│   │   │   └── AndroidManifest.xml
│   │   │
│   │   └── test/
│   │       └── java/com/example/journals_issues_pubs/
│   │
│   ├── keepRules/
│   └── build.gradle.kts
│
├── gradle/
│   └── libs.versions.toml
├── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── local.properties
├── settings.gradle.kts
├── .gitignore
├── README.md
└── docs/
    └── images/              # Capturas utilizadas en esta documentación
```

La estructura reproduce el árbol de desarrollo proporcionado, con `README.md` y `docs/images/` añadidos para la documentación. Los archivos generados localmente (por ejemplo, `.gradle/` y `local.properties`) no deben confundirse con los archivos necesarios para distribuir el código fuente.

## Desarrollo e implementación

### 1. AndroidManifest.xml — Configuración principal

El manifiesto es uno de los archivos iniciales generados por Android Studio. Declara los componentes de la aplicación, su tema, iconos y permisos. En este proyecto se añade el permiso `INTERNET` para consultar el servicio REST, y se registra `RevistasActivity` como punto de entrada. Las actividades internas se declaran con `android:exported="false"` para limitar su inicio directo desde otras aplicaciones.

![Figura 1. AndroidManifest.xml en Android Studio](docs/images/01-android-manifest.webp)

<sub>Figura 1. Configuración del manifiesto y declaración del permiso de Internet.</sub>

**Código principal del manifiesto:**

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.Journals_Issues_Pubs">

        <activity
            android:name=".HtmlActivity"
            android:exported="false" />

        <activity
            android:name=".PubsActivity"
            android:exported="false" />

        <activity
            android:name=".IssuesActivity"
            android:exported="false" />

        <activity
            android:name=".RevistasActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

    </application>

</manifest>
```

### 2. Issue.kt — Modelo de ediciones

La clase `Issue` representa una edición de una revista científica. Define el identificador, título, volumen, número, año, fecha, DOI y portada. Su función `desde(JSONObject)` convierte los datos recibidos del servicio en un objeto Kotlin que puede utilizarse en las listas de ediciones.

![Figura 2. Modelo Issue](docs/images/02-modelo-issue.webp)

<sub>Figura 2. Propiedades del modelo Issue y transformación de los datos JSON.</sub>

### 3. Publicacion.kt — Modelo de publicaciones

Representa los artículos científicos de una edición. Según el diseño proporcionado, agrupa el título, resumen, autores, fecha, sección, DOI y enlaces a los formatos PDF y HTML. Este modelo permite organizar los metadatos y asociar cada artículo con sus formatos de lectura.

> Captura de la figura 3 pendiente. La tercera imagen recibida repite el archivo `Issue.kt`; no corresponde a `Publicacion.kt`.

<!-- Al disponer de la captura correcta, eliminar la nota anterior y activar la línea siguiente. -->
<!-- ![Figura 3. Modelo Publicacion](docs/images/03-modelo-publicacion.webp) -->

### 4. Revista.kt — Modelo de revistas

La clase `Revista` define el identificador, nombre, sigla, portada y descripción de cada revista. La función `desde(JSONObject)` obtiene estos valores de la respuesta JSON mediante campos como `journal_id`, `name`, `abbreviation`, `portada` y `description`.

![Figura 4. Modelo Revista](docs/images/04-modelo-revista.webp)

<sub>Figura 4. Modelo de datos utilizado en el listado de revistas científicas.</sub>

### 5. Api.kt — Comunicación con el servicio REST

El objeto `Api` centraliza las solicitudes de red mediante Volley. Utiliza la URL base institucional, mantiene una cola de peticiones (`RequestQueue`) y dispone de un método `get` que recibe la ruta y funciones de respuesta o error. La información devuelta se procesa como un `JSONArray`, permitiendo reutilizar el acceso al servicio desde las diferentes actividades.

![Figura 5. API con Volley](docs/images/05-api-volley.webp)

<sub>Figura 5. Configuración de Volley y del servicio REST de la UTEQ.</sub>

### 6. HtmlActivity.kt — Visualización de HTML

Esta actividad recibe la URL de un artículo mediante un `Intent` y comprueba su validez antes de cargarla en un `WebView`. En el código mostrado se deshabilitan JavaScript, el acceso a archivos y el acceso a contenido local; también se establece un `WebViewClient` que verifica los enlaces durante la navegación. Estas medidas restringen determinados comportamientos del visor y no constituyen por sí solas una auditoría completa de seguridad.

![Figura 6. HtmlActivity](docs/images/06-html-activity.webp)

<sub>Figura 6. Configuración del WebView y validación de navegación.</sub>

### 7. Enlaces.kt — Validación y descarga

El objeto `Enlaces` comprueba que las URL utilicen HTTPS y correspondan al host `revistas.uteq.edu.ec`. La función de descarga transforma las rutas de visualización de artículos en rutas de descarga cuando corresponde, y emplea `DownloadManager` para gestionar el archivo PDF y notificar al usuario al finalizar.

![Figura 7. Validación de enlaces y descarga](docs/images/07-enlaces.webp)

<sub>Figura 7. Comprobación de enlaces institucionales y solicitud de descarga.</sub>

### 8. IssuesActivity.kt — Listado de ediciones

Recibe el identificador `journal_id` de la revista seleccionada mediante un `Intent`. Si el identificador está vacío, finaliza la actividad. Organiza las ediciones en una lista de objetos `Issue` y utiliza `IssueAdapter` para presentar sus datos y facilitar la navegación hacia las publicaciones de una edición.

![Figura 8. IssuesActivity](docs/images/08-issues-activity.webp)

<sub>Figura 8. Recepción del identificador y preparación del listado de ediciones.</sub>

### 9. PubsActivity.kt — Listado de artículos científicos

Según la estructura funcional del proyecto, recibe el identificador de la edición seleccionada y presenta sus artículos científicos. Trabaja con el modelo `Publicacion` y el adaptador de publicaciones para ofrecer los datos de cada artículo y los accesos a PDF y HTML disponibles.

> Captura de la figura 9 pendiente: no se adjuntó una imagen de `PubsActivity.kt`.

<!-- ![Figura 9. PubsActivity](docs/images/09-pubs-activity.webp) -->

### 10. RevistaActivity.kt / RevistasActivity.kt — Consulta de revistas

El componente de consulta de revistas obtiene los datos del servicio REST y presenta las revistas científicas disponibles mediante el modelo `Revista` y su adaptador. El árbol facilitado incluye tanto `RevistaActivity.kt` como `RevistasActivity.kt`; el manifiesto registra específicamente `RevistasActivity` como actividad de inicio. No se dispone de la captura del código de esta sección para precisar la distribución de responsabilidades entre ambos archivos.

> Captura de la figura 10 pendiente: no se adjuntó una imagen de la actividad de revistas.

<!-- ![Figura 10. Actividad de revistas](docs/images/10-revistas-activity.webp) -->

## Resultados de la aplicación

Las siguientes capturas muestran la interfaz obtenida durante el desarrollo, desde el listado inicial hasta la visualización de artículos científicos. Los conteos corresponden a la ejecución capturada y pueden cambiar con las actualizaciones del servicio institucional.

### 11. Pantalla principal — Revistas científicas

La pantalla inicial muestra las tres revistas disponibles: Ciencias Sociales y Económicas, Ciencia y Tecnología e InGenio. Cada tarjeta incluye la portada, sigla, nombre, descripción y acceso a sus ediciones.

<p align="center">
  <img src="docs/images/11-pantalla-principal.webp" alt="Pantalla principal con tres revistas científicas." width="300">
</p>
<p align="center"><sub>Figura 11. Pantalla principal con tres revistas científicas.</sub></p>

### 12. Ediciones de Ciencias Sociales y Económicas

Se observan 20 ediciones de CSYE en la ejecución capturada. Cada elemento presenta su portada, volumen, número, año, fecha de publicación y DOI, junto con la opción de consultar los artículos.

<p align="center">
  <img src="docs/images/12-ediciones-csye.webp" alt="Listado de ediciones de Ciencias Sociales y Económicas." width="300">
</p>
<p align="center"><sub>Figura 12. Listado de ediciones de Ciencias Sociales y Económicas.</sub></p>

### 13. Contenido de un artículo de CSYE

Ejemplo de lectura en HTML de un artículo sobre deporte y salud mental. La vista permite acceder al contenido académico, aunque en la captura se observan problemas de ajuste del texto al ancho de la pantalla.

<p align="center">
  <img src="docs/images/13-articulo-csye.webp" alt="Visualización HTML de un artículo de CSYE." width="300">
</p>
<p align="center"><sub>Figura 13. Visualización HTML de un artículo de CSYE.</sub></p>

### 14. Ediciones de Ciencia y Tecnología

La pantalla muestra 38 ediciones de Ciencia y Tecnología en la ejecución capturada, organizadas en tarjetas con portada y metadatos de publicación.

<p align="center">
  <img src="docs/images/14-ediciones-cyt.webp" alt="Listado de ediciones de Ciencia y Tecnología." width="300">
</p>
<p align="center"><sub>Figura 14. Listado de ediciones de Ciencia y Tecnología.</sub></p>

### 15. Contenido de un artículo de Ciencia y Tecnología

Se presenta un documento PDF sobre la concentración de cadmio en suelos y semillas de cacao. La captura evidencia la apertura del artículo en un visor PDF compatible con el dispositivo.

<p align="center">
  <img src="docs/images/15-articulo-cyt.webp" alt="Lectura de un artículo de Ciencia y Tecnología en PDF." width="300">
</p>
<p align="center"><sub>Figura 15. Lectura de un artículo de Ciencia y Tecnología en PDF.</sub></p>

### 16. Ediciones de InGenio

Se visualizan 15 ediciones de InGenio en la ejecución capturada, con sus respectivas portadas, volumen, número, año, fecha y DOI.

<p align="center">
  <img src="docs/images/16-ediciones-ingenio.webp" alt="Listado de ediciones de InGenio." width="300">
</p>
<p align="center"><sub>Figura 16. Listado de ediciones de InGenio.</sub></p>

### 17. Artículos científicos — Opciones PDF y HTML

Al ingresar en una edición de InGenio, se muestra una lista de ocho artículos en la captura, con título, autores, fecha, DOI y botones para consultar el contenido en formato PDF o HTML.

<p align="center">
  <img src="docs/images/17-articulos-ingenio.webp" alt="Listado de artículos con botones PDF y HTML." width="300">
</p>
<p align="center"><sub>Figura 17. Listado de artículos con botones PDF y HTML.</sub></p>

### 18. Contenido de un artículo de InGenio

Se muestra el contenido HTML de un artículo sobre transformación urbana y apropiación del espacio público en Quevedo. La captura permite apreciar el acceso al texto científico y también la necesidad de mejorar su adaptación al ancho del dispositivo.

<p align="center">
  <img src="docs/images/18-articulo-ingenio.webp" alt="Visualización HTML de un artículo de InGenio." width="300">
</p>
<p align="center"><sub>Figura 18. Visualización HTML de un artículo de InGenio.</sub></p>

## Instalación y ejecución

### Requisitos

- Android Studio y Android SDK compatibles con la configuración Gradle del proyecto.
- JDK compatible con la versión de Gradle y del Android Gradle Plugin utilizados.
- Emulador Android o dispositivo físico compatible con el `minSdk` declarado en `app/build.gradle.kts`.
- Conexión a Internet para consultar el servicio de la UTEQ.
- Visor PDF compatible en el dispositivo para abrir los archivos descargados.

### Pasos

1. Clonar el repositorio desde GitHub mediante el botón **Code** de la página del proyecto, o descargar el código fuente en ZIP.
2. Abrir la carpeta `Journals_Issues_Pubs` desde **File > Open** en Android Studio.
3. Sincronizar las dependencias de Gradle y aceptar la instalación de los componentes del SDK que solicite el IDE.
4. Seleccionar un emulador o conectar un dispositivo Android con depuración USB habilitada.
5. Ejecutar el módulo `app` mediante el botón **Run**.
6. Comprobar la carga de revistas, seleccionar una edición y consultar los artículos disponibles.

También es posible compilar el APK de depuración con el Gradle Wrapper desde la raíz del proyecto, si está completo:

```bash
# Linux / macOS
./gradlew assembleDebug
```

```powershell
# Windows
.\gradlew.bat assembleDebug
```

La salida habitual es `app/build/outputs/apk/debug/app-debug.apk`. Las versiones exactas del SDK y de las dependencias deben revisarse en los archivos Gradle del proyecto; no se fijan valores que no fueron proporcionados.

## Consideraciones y mejoras futuras

- Mejorar la adaptación de las vistas HTML a pantallas móviles para evitar texto superpuesto o desplazamiento horizontal excesivo.
- Incorporar búsqueda y filtrado por revista, año, título o autor.
- Considerar almacenamiento en caché para consultas con conectividad limitada.
- Ampliar las pruebas de errores de red, enlaces y descarga de documentos.

Estas propuestas son mejoras futuras, no funcionalidades confirmadas del desarrollo actual.

## Conclusión

Journals Issues Pubs integra el consumo de servicios REST con el desarrollo nativo en Kotlin para ofrecer un punto de acceso a las revistas científicas de la UTEQ. La organización de datos por revistas, ediciones y publicaciones facilita la navegación y permite consultar contenido académico en los formatos disponibles desde un dispositivo Android.

## Fuente de información y créditos

Los contenidos científicos, portadas y metadatos corresponden a las revistas y a sus respectivos autores y editores. La aplicación consume el servicio institucional de la Universidad Técnica Estatal de Quevedo; este repositorio documenta el desarrollo del cliente Android y no implica por sí mismo una afiliación o certificación oficial de la UTEQ.

- [Portal de revistas científicas UTEQ](https://revistas.uteq.edu.ec/)
- [Ciencias Sociales y Económicas](https://revistas.uteq.edu.ec/index.php/csye)
- [Ciencia y Tecnología](https://revistas.uteq.edu.ec/index.php/cyt)
- [InGenio](https://revistas.uteq.edu.ec/index.php/ingenio)

> No se especificó una licencia para el código del proyecto. Los derechos de los contenidos científicos se rigen por las condiciones de sus respectivas publicaciones.
