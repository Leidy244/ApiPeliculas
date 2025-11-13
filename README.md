
# Gestión de Películas – README

Proyecto CRUD de películas con Java Servlet (Gson) + DAO JDBC + frontend HTML/Bootstrap y consumo opcional de TMDB.

## Tecnologías

- Java Servlet (Jakarta/Javax)
- Gson (serialización JSON)
- JDBC (MySQL/compatible)
- Bootstrap 5, jQuery, SweetAlert2 (frontend)
- TMDB API (opcional, para autocompletar)

## Arquitectura

- `MovieServlet`: expone API REST en `/movies`
- `MovieDAO`: operaciones JDBC sobre tabla `peliculas`
- `Movie`: modelo de datos (campos mapeados 1:1 con DB)
- UI estática HTML que consume la API con `fetch`

## Endpoints

Base URL de ejemplo: `http://localhost:8080/ApiMovie`

- **[GET]** `/movies`  
  Lista todas las películas.
- **[GET]** `/movies/{id}`  
  Devuelve una película por ID.
- **[POST]** `/movies`  
  Crea una nueva película. Requiere `codigoRegistro` y `titulo`.
- **[PUT]** `/movies/{id}`  
  Actualiza una película existente. Requiere `codigoRegistro` y los campos a conservar.
- **[DELETE]** `/movies/{id}`  
  Elimina una película por ID.
- **[OPTIONS]** `/movies` o `/movies/{id}`  
  Preflight CORS.

Respuestas JSON estándar:
- Éxito: `{ "success": true, "movie": { ... } }` o `{ "success": true, "movies": [ ... ] }`
- Error: `{ "success": false, "error": "mensaje" }`

## Esquema de datos (Movie)

- `id`: Integer
- `codigoRegistro`: String (único, obligatorio)
- `tmdbId`: Integer (opcional)
- `titulo`: String (obligatorio en POST)
- `tituloOriginal`: String
- `sinopsis`: String
- `fechaEstreno`: LocalDate (ISO `yyyy-MM-dd` o `dd/MM/yyyy`)
- `duracion`: Integer (minutos)
- `idioma`: String
- `paisOrigen`: String
- `generos`: String (separado por comas o pipes)
- `calificacion`: Double
- `popularidad`: Double
- `posterUrl`: String
- `backdropUrl`: String
- `nombreUsuario`: String
- `emailUsuario`: String
- `calificacionPersonal`: Integer
- `resenaPersonal`: String
- `visto`: Boolean
- `fechaVista`: LocalDate (ISO o `dd/MM/yyyy`)
- `fechaRegistro`: LocalDateTime (ISO; se asigna en el servidor al crear)

## Base de datos

Tabla sugerida `peliculas` (ajusta tipos a tu motor):

```sql
CREATE TABLE peliculas (
  id INT AUTO_INCREMENT PRIMARY KEY,
  codigo_registro VARCHAR(50) NOT NULL UNIQUE,
  tmdb_id INT NULL,
  titulo VARCHAR(255) NOT NULL,
  titulo_original VARCHAR(255),
  sinopsis TEXT,
  fecha_estreno DATE,
  duracion INT,
  idioma VARCHAR(20),
  pais_origen VARCHAR(100),
  generos VARCHAR(255),
  calificacion DECIMAL(4,2),
  popularidad DECIMAL(10,2),
  poster_url VARCHAR(500),
  backdrop_url VARCHAR(500),
  nombre_usuario VARCHAR(100),
  email_usuario VARCHAR(150),
  calificacion_personal INT,
  resena_personal TEXT,
  visto TINYINT(1),
  fecha_vista DATE,
  fecha_registro DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Configura `DataBaseConnection` con tu pool/driver y credenciales.

## CORS

El servlet añade:
- `Access-Control-Allow-Origin: *`
- `Access-Control-Allow-Methods: GET,POST,PUT,DELETE,OPTIONS`
- `Access-Control-Allow-Headers: Content-Type`

## Ejemplos cURL

- **Listar**:
  ```bash
  curl http://localhost:8080/ApiMovie/movies
  ```

- **Obtener por ID**:
  ```bash
  curl http://localhost:8080/ApiMovie/movies/6
  ```

- **Crear**:
  ```bash
  curl -X POST http://localhost:8080/ApiMovie/movies \
    -H "Content-Type: application/json" \
    -d '{"codigoRegistro":"MV-001","titulo":"Mi nueva película"}'
  ```

- **Editar (PUT)**:
  ```bash
  curl -X PUT http://localhost:8080/ApiMovie/movies/6 \
    -H "Content-Type: application/json" \
    -d '{"codigoRegistro":"MV-001","titulo":"Título actualizado"}'
  ```

- **Eliminar**:
  ```bash
  curl -X DELETE http://localhost:8080/ApiMovie/movies/6
  ```

## Frontend

Archivo HTML único que:
- Lista, filtra y pagina visualmente (búsqueda local) las películas.
- Modales para crear/editar/ver detalles.
- Previews de imágenes.
- Integración con TMDB para autocompletar datos (requiere `TMDB_API_KEY` válida).

Para usarlo:
- Actualiza `BACKEND_URL` si tu contexto cambia.
- Abre el HTML en un servidor estático o directamente en el navegador.
- Asegúrate que el backend esté en ejecución y accesible.

## Formatos de fecha

- `fechaEstreno` y `fechaVista`: `yyyy-MM-dd` o `dd/MM/yyyy`.
- `fechaRegistro`: ISO LocalDateTime (servidor lo establece en POST).

## Errores comunes

- 400 JSON inválido o falta `codigoRegistro`/`titulo`.
- 409 `codigoRegistro` duplicado.
- 404 ID inexistente.
- PUT con body incorrecto: no enviar `{success, movie}`; enviar solo el objeto Movie plano.

## Puesta en marcha

1. Crear base de datos y tabla `peliculas`.
2. Configurar `DataBaseConnection` (driver, URL, usuario, contraseña).
3. Desplegar la app en tu servidor (Tomcat/Jetty).
4. Verificar endpoint base `GET /movies`.
5. Abrir el HTML y operar.

## Variables/Claves

- TMDB: define `TMDB_API_KEY` en el HTML.

