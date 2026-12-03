# Tarea 5 · Agregar un repositorio (Mars Photos)

**Curso:** Kotlin / Android
**Alumno:** AlexLM03
**App:** Mars Photos (`com.example.marsphotos`)
**Codelab:** [Add a repository](https://developer.android.com/codelabs/basic-android-kotlin-compose-add-repository?hl=es-419)

## ¿Qué hace la app?

Consume un servicio web que devuelve fotos de Marte (API de ejemplo de Android) y las muestra en
una cuadrícula. La app maneja tres estados de UI: **cargando**, **éxito** y **error**, e incluye un
botón para reintentar cuando falla la conexión.

## ¿Qué se practicó?

- Consumo de una **API REST** con **Retrofit** y `kotlinx.serialization`.
- Definición del servicio (`MarsApiService`) con anotaciones `@GET`.
- Modelo de datos (`MarsPhoto`) con `@Serializable`.
- Patrón **repositorio**: `MarsPhotosRepository` como única puerta de entrada a los datos.
- **Inyección de dependencias manual** con `AppContainer` y `MarsPhotosApplication`.
- `ViewModel` (`MarsViewModel`) que expone un `MarsUiState` (Loading / Success / Error).
- Corrutinas y `viewModelScope` para llamadas de red sin bloquear la UI.
- Manejo de excepciones con `try/catch` y mensajes de error.
- Carga de imágenes de red con **Coil** (`AsyncImage`).
- Cuadrícula adaptable con `LazyVerticalGrid`.
- Permiso `INTERNET` en el manifiesto y política de red en claro para el servidor de pruebas.

## Cómo ejecutar

1. Abre la carpeta en **Android Studio**.
2. Ejecuta el módulo `app` con conexión a Internet (emulador o dispositivo, API 24+).

Por consola:

```bash
./gradlew assembleDebug
```

## Estructura principal

```
app/src/main/java/com/example/marsphotos/
├── data/
│   ├── MarsPhotosRepository.kt  # Repositorio
│   └── AppContainer.kt          # Retrofit + servicio
├── model/MarsPhoto.kt           # Modelo serializable
├── network/MarsApiService.kt    # Endpoint REST
├── ui/
│   ├── MarsPhotosApp.kt         # Navegación y tema
│   ├── screens/HomeScreen.kt    # Cuadrícula, loading y error
│   └── screens/MarsViewModel.kt # Estado de la UI
└── MarsPhotosApplication.kt
```

## Idea clave para la exposición

La UI nunca llama a Retrofit directamente: pide los datos al **repositorio** a través del
**ViewModel**, que traduce la respuesta de red a estados simples que Compose puede dibujar.
