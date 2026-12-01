# Mi plan Universitario

App para estudiantes de universidades argentinas: plan por cuatrimestre, mapa de correlativas, notas y promedio, fechas de inscripción y semana de cursada.

Sitio: https://reafley.github.io/Mi-Plan-Universitario/

- `index.html`: toda la app.
- `planes.json`, `catalogo.json`, `calendarios.json`: datos de carreras, planes y calendarios.
- `config.js`: configuración pública de Firebase (ingreso con Google y guardado en Firestore).
- `firestore.rules`: reglas de Firestore. Se pegan en Firebase → Firestore Database → Reglas.

Los datos de cada persona se guardan en `usuarios/<uid>/datos/<carrera>` y solo esa persona los puede leer o escribir.
