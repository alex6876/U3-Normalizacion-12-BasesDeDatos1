# Normalización de Bases de Datos 12

## Descripción

Este documento detalla el proceso de normalización de bases de datos para una red social o plataforma de publicaciones técnicas, recorriendo desde la forma no normalizada o inicial (0FN) y la primera forma normal (1FN) hasta la segunda forma normal (2FN) y tercera forma normal (3FN), abarcando usuarios, seguimientos, publicaciones, etiquetas, reacciones, comentarios y respuestas a comentarios.

---

## Proceso de Normalización

### Normalización Forma 0 (0FN)

Tabla inicial con valores múltiples o campos compuestos:

* `id_username`, `Usuario_datos / cuenta`, `Seguimiento_datos`, `id_publicacion`, `Publicación_media / fecha_hora`, `id_etiqueta`, `Etiqueta_datos / cat`, `Reacción_datos`, `id_comentario`, `Comentario_datos / resp`

### Primera Forma Normal (1FN)

Se atomizan los campos y se separan los registros en columnas individuales:

* `id_username`, `correo_electronico`, `fecha_alta`, `id_seguidor`, `id_seguido`, `estado_seguimiento`, `id_publicacion`, `descripción_pub`, `fecha_publicación`, `id_etiqueta`, `etiqueta_nombre`, `categoria_etiqueta`, `tipo_de_reacción`, `id_comentario`, `texto_comentario`, `fecha_hora_comentario`

---

## Estructura de Tablas y Atributos (2FN)

### 1. Usuarios_2FN

* **PK (Clave Primaria):** `id_username`
* **Atributos:**
* `correo_electronico`
* `contraseña`
* `biografia`
* `fecha_alta`



### 2. Seguimientos_2FN

* **FK (Claves Foráneas):**
* `id_seguidor` (asociado a Usuarios)
* `id_seguido` (asociado a Usuarios)


* **Atributos:**
* `fecha_seguimiento`
* `estado_seguimiento`
* `notificaciones`



### 3. Publicaciones_2FN

* **PK (Clave Primaria):** `id_publicacion`
* **FK (Claves Foráneas):** `id_username` (asociado a Usuarios)
* **Atributos:**
* `url_imagen`
* `descripción`
* `fecha_publicación`
* `hora_de_publicación`



### 4. Etiquetas_2FN

* **PK (Clave Primaria):** `id_etiqueta`
* **Atributos:**
* `nombre`
* `categoria`
* `descripción`
* `fecha_creacion`



### 5. Publicacion_Etiqueta_2FN

* **FK (Claves Foráneas):**
* `id_publicación` (asociado a Publicaciones)
* `id_etiqueta` (asociado a Etiquetas)


* **Atributos:**
* `id_nombre_hashtag` *(figura en el bloque de 2FN del diagrama)*



### 6. Reacciones_2FN

* **FK (Claves Foráneas):**
* `id_username` (asociado a Usuarios)
* `id_publicacion` (asociado a Publicaciones)


* **Atributos:**
* `tipo_de_reacción`



### 7. Comentarios_2FN

* **PK (Clave Primaria):** `id_comentario`
* **FK (Claves Foráneas):**
* `id_username` (asociado a Usuarios)
* `id_publicación` (asociado a Publicaciones)


* **Atributos:**
* `texto`
* `fecha_hora`



### 8. Responde_Comentarios_2FN

* **FK (Claves Foráneas):**
* `id_comentario` (asociado a Comentarios)
* `id_username` (asociado a Usuarios)
* `id_publicación` (asociado a Publicaciones)



---

## Estructura de Tablas y Atributos (3FN)

### 1. Usuarios_3FN

* **PK (Clave Primaria):** `id_username`
* **Atributos:**
* `correo_electronico`
* `contraseña`
* `biografia`
* `fecha_alta`



### 2. Seguimientos_3FN

* **PK / FK (Claves Primarias y Foráneas Compuestas):**
* `id_seguidor` (asociado a Usuarios)
* `id_seguido` (asociado a Usuarios)


* **Atributos:**
* `fecha_seguimiento`
* `estado_seguimiento`
* `notificaciones`



### 3. Publicaciones_3FN

* **PK (Clave Primaria):** `id_publicacion`
* **FK (Claves Foráneas):** `id_username` (asociado a Usuarios)
* **Atributos:**
* `url_imagen`
* `descripción`
* `fecha_publicación`
* `hora_de_publicación`



### 4. Etiquetas_3FN

* **PK (Clave Primaria):** `id_etiqueta`
* **Atributos:**
* `nombre`
* `categoria`
* `descripción`
* `fecha_creacion`



### 5. Publicacion_Etiqueta_3FN

* **PK / FK (Claves Primarias y Foráneas Compuestas):**
* `id_publicación` (asociado a Publicaciones)
* `id_etiqueta` (asociado a Etiquetas)



### 6. Tabla Reacciones_3FN

* **PK / FK (Claves Primarias y Foráneas Compuestas):**
* `id_username` (asociado a Usuarios)
* `id_publicación` (asociado a Publicaciones)


* **Atributos:**
* `tipo_de_reacción`



### 7. Comentarios_3FN

* **PK (Clave Primaria):** `id_comentario`
* **FK (Claves Foráneas):**
* `id_username` (asociado a Usuarios)
* `id_publicación` (asociado a Publicaciones)


* **Atributos:**
* `texto`
* `fecha_hora`



### 8. Responde_Comentarios_3FN

* **PK / FK (Claves Primarias y Foráneas Compuestas):**
* `id_comentario` (asociado a Comentarios)
* `id_username` (asociado a Usuarios)



---

## Relaciones Principales

* **Usuarios y Seguimientos:** Las relaciones de seguimiento entre cuentas se modelan vinculando `id_seguidor` e `id_seguido` hacia `Usuarios`.
* **Usuarios y Publicaciones:** Cada publicación es creada por un usuario identificado mediante `id_username`.
* **Publicaciones y Etiquetas (`Publicacion_Etiqueta`):** La asociación de etiquetas o hashtags a las publicaciones se gestiona mediante `id_publicación` e `id_etiqueta`.
* **Usuarios y Publicaciones (`Tabla Reacciones`):** Las reacciones de los usuarios sobre publicaciones se registran vinculando `id_username` e `id_publicación`.
* **Usuarios, Publicaciones y Comentarios (`Comentarios` y `Responde_Comentarios`):** Los comentarios y las respuestas asociadas a ellos vinculan el comentario, la publicación y el usuario correspondiente.











<img width="2560" height="1541" alt="Normalización 12 drawio" src="https://github.com/user-attachments/assets/c0164054-749a-4540-8f2f-3a9755c84b8e" />
