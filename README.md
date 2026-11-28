# Laboratorio 1 — Aplicaciones Android

Aplicación académica introductoria hecha con **Kotlin** y **Jetpack Compose**. La pantalla principal muestra un saludo con el nombre del estudiante y su carné.

## Contenido

- `app/`: módulo Android con la actividad principal y el tema de Compose.
- `gradle/`, `gradlew` y `gradlew.bat`: configuración y wrapper de Gradle.

## Ejecutar

Abre el proyecto en Android Studio, sincroniza Gradle y ejecútalo en un emulador o dispositivo Android. También puedes compilar el APK de depuración con el wrapper:

```bash
./gradlew assembleDebug
```

En Windows:

```bat
gradlew.bat assembleDebug
```

Requisitos: Android Studio, JDK y Android SDK compatibles con la configuración Gradle del proyecto.
