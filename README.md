NADLE

Aplicación en Flutter que guía paso a paso a personas en México en trámites y servicios (salud, migración, educación y empleo), con traducción dinámica, lectura en voz alta (TTS), asistente conversacional y mapa de centros de apoyo.

Funcionalidades

* Onboarding multilingüe: Selección de país, idioma (incluyendo lenguas nativas/criollas), traducción de la interfaz y nivel de lectura.
* Guías y checklist: Pasos accionables y documentos útiles por servicio con seguimiento de progreso.
* Asistente personal: Chat en el idioma del usuario con reproducción de respuestas por voz.
* Mapa y rutas: Búsqueda de centros por categoría (`flutter_map` + OpenStreetMap), indicaciones paso a paso y enlace a Google Maps.
* Sesión local: Persistencia de perfil e idioma con `SharedPreferences`.

 Requisitos y ejecución

1. Instala dependencias (`provider`, `http`, `shared_preferences`, `flutter_tts`, `flutter_map`, `latlong2`, `url_launcher`):
   ```bash

   Se corre en la terminal escribes lo siguiente "flutter run -d edge"

   
