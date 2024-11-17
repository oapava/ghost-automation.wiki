# Listado de funcionalidades

| Funcionalidad    | Descripción                                                             | Escenario                                                         | Asignado      | Identificador | Herramienta |
|------------------|-------------------------------------------------------------------------|-------------------------------------------------------------------|---------------|---------------|-------------|
| Crear Post       | Crear y publicar un post básico sin formato especial.                   | 1. Hacer Login                                                    | Edwin         | 1             | Cypress     |
|                  |                                                                         | 2. Ingresar al módulo de Post                                     |               |               |             |
|                  |                                                                         | 3. Hacer click en New Post                                        |               |               |             |
|                  |                                                                         | 4. Ingresar un título para el post                                |               |               |             |
|                  |                                                                         | 5. Dar click en publicar                                          |               |               |             |
|                  |                                                                         | 6. Dar click en continuar al review final                         |               |               |             |
|                  |                                                                         | 7. Dar click en publicar post                                     |               |               |             |
|                  |                                                                         | 8. Ver Post                                                       |               |               |             |
| Crear Post       | Crear y publicar un post con texto en negrita usando Markdown.          | 1. Hacer Login                                                    | Omar          | 2             | Cypress     |
|                  |                                                                         | 2. Ingresar al módulo de Post                                     |               |               |             |
|                  |                                                                         | 3. Agregar New Post                                               |               |               |             |
|                  |                                                                         | 4. Ingresar texto en negrita con markdown en el contenido del Post |               |               |             |
|                  |                                                                         | 5. Dar click en publicar                                          |               |               |             |
|                  |                                                                         | 6. Dar click en continuar                                         |               |               |             |
|                  |                                                                         | 7. Dar click en confirmar                                         |               |               |             |
| Crear Post       | Crear y publicar un post con contenido formateado usando Markdown.      | 1. Hacer Login                                                    | Edwin         | 3             | Cypress     |
|                  |                                                                         | 2. Ingresar al módulo de Post                                     |               |               |             |
|                  |                                                                         | 3. Agregar New Post                                               |               |               |             |
|                  |                                                                         | 4. Ingresar contenido en el Post con markdown                     |               |               |             |
|                  |                                                                         | 5. Dar click en publicar                                          |               |               |             |
|                  |                                                                         | 6. Dar click en continuar                                         |               |               |             |
|                  |                                                                         | 7. Dar click en confirmar                                         |               |               |             |
| Eliminar Post    | Eliminar un post creado previamente desde el módulo de configuraciones. | 1. Hacer Login                                                    | Edwin         | 6             | Cypress     |
|                  |                                                                         | 2. Ingresar al módulo de Post                                     |               |               |             |
|                  |                                                                         | 3. Seleccionar y ingresar un post creado                          |               |               |             |
|                  |                                                                         | 4. Abrir settings                                                 |               |               |             |
|                  |                                                                         | 5. Eliminar post                                                  |               |               |             |
|                  |                                                                         | 6. Regresar al módulo de post                                     |               |               |             |
| Creación de tags | Crear un tag y asociarlo a una publicación.                             | 1. Hacer Login                                                    | Omar          | 16            | Cypress     |
|                  |                                                                         | 2. Ingresar al módulo tags                                        |               |               |             |
|                  |                                                                         | 3. Seleccionar nueva etiqueta                                     |               |               |             |
|                  |                                                                         | 4. Ingresar un nombre para el tag                                 |               |               |             |
|                  |                                                                         | 5. Seleccionar un Slug                                            |               |               |             |
|                  |                                                                         | 6. Agregar una descripción                                        |               |               |             |
|                  |                                                                         | 7. Dar click en save                                              |               |               |             |
|                  |                                                                         | 8. Crear o editar una publicación                                 |               |               |             |
|                  |                                                                         | 9. Seleccionar add tags y asociar la etiqueta creada              |               |               |             |
|                  |                                                                         | 10. Ingresar al módulo de tags                                    |               |               |             |
|                  |                                                                         | 11. Validar que el post esté asociado a la etiqueta creada        |               |               |             |
| Escenario        | Descripción                                                            | Paso                                                            | Responsable   | ID Escenario | Herramienta |
|------------------|------------------------------------------------------------------------|-----------------------------------------------------------------| ------------- |--------------|-------------|
| Crear Post       | Crear un Post con un título y guardar este nuevo post                  | 1. Hacer Login                                                  | Pablo         | 1            | Kraken      |
|                  |                                                                        | 2. Ingresar al módulo post                                      |               |              |             |
|                  |                                                                        | 3. Seleccionar nuevo post                                       |               |              |             |
|                  |                                                                        | 4. Dar click en ingresar contenido                              |               |              |             |
|                  |                                                                        | 5. Introducir el texto en markdown                              |               |              |             |
|                  |                                                                        | 6. Haz clic en el campo de entrada para el título               |               |              |             |
|                  |                                                                        | 7. Click en botón de publicar                                   |               |              |             |
|                  |                                                                        | 8. Click en botón de confirmar                                  |               |              |             |
|                  |                                                                        | 9. Click en ver post                                            |               |              |             |
|                  |                                                                        | 10. Validar que el post contenga el título                      |               |              |             |
| Crear Post       | Crear un Post con un contenido en markdown y guardar este nuevo post   | 1. Hacer Login                                                  | Pablo         | 2            | Kraken      |
|                  |                                                                        | 2. Ingresar al módulo post                                      |               |              |             |
|                  |                                                                        | 3. Seleccionar nuevo post                                       |               |              |             |
|                  |                                                                        | 4. Haz clic en el campo de entrada para el contenido            |               |              |             |
|                  |                                                                        | 5. Introducir contenido en markdown                             |               |              |             |
|                  |                                                                        | 6. Haz clic en el campo de entrada para el título               |               |              |             |
|                  |                                                                        | 7. Click en botón de publicar                                   |               |              |             |
|                  |                                                                        | 8. Click en botón de confirmar                                  |               |              |             |
|                  |                                                                        | 9. Click en ver post                                            |               |              |             |
|                  |                                                                        | 10. Validar que el post contenga el contenido y el título       |               |              |             |
| Escenario        | Descripción                                                            | Paso                                                            | Responsable   | ID Escenario | Herramienta |
|-------------------|------------------------------------------------------------------------|-----------------------------------------------------------------| ------------- |--------------|-------------|
| Crear Post       | Crear un Post con un título y guardar este nuevo post                  | 1. Hacer Login                                                  | Pablo         | 1            | Kraken      |
|                  |                                                                        | 2. Ingresar al módulo post                                      |               |              |             |
|                  |                                                                        | 3. Seleccionar nuevo post                                       |               |              |             |
|                  |                                                                        | 4. Dar click en ingresar contenido                              |               |              |             |
|                  |                                                                        | 5. Introducir el texto en markdown                              |               |              |             |
|                  |                                                                        | 6. Haz clic en el campo de entrada para el título               |               |              |             |
|                  |                                                                        | 7. Click en botón de publicar                                   |               |              |             |
|                  |                                                                        | 8. Click en botón de confirmar                                  |               |              |             |
|                  |                                                                        | 9. Click en ver post                                            |               |              |             |
|                  |                                                                        | 10. Validar que el post contenga el título                      |               |              |             |
| Crear Post       | Crear un Post con un contenido en markdown y guardar este nuevo post   | 1. Hacer Login                                                  | Pablo         | 2            | Kraken      |
|                  |                                                                        | 2. Ingresar al módulo post                                      |               |              |             |
|                  |                                                                        | 3. Seleccionar nuevo post                                       |               |              |             |
|                  |                                                                        | 4. Haz clic en el campo de entrada para el contenido            |               |              |             |
|                  |                                                                        | 5. Introducir contenido en markdown                             |               |              |             |
|                  |                                                                        | 6. Haz clic en el campo de entrada para el título               |               |              |             |
|                  |                                                                        | 7. Click en botón de publicar                                   |               |              |             |
|                  |                                                                        | 8. Click en botón de confirmar                                  |               |              |             |
|                  |                                                                        | 9. Click en ver post                                            |               |              |             |
|                  |                                                                        | 10. Validar que el post contenga el contenido y el título       |               |              |             |
| Crear Post       | Crear un Post en draft, agregar contenido en markdown y guardar        | 1. Navegar a la página <URLBASE>                                | Pablo         | 3            | Kraken      |
|                  |                                                                        | 2. Iniciar sesión en Ghost usando <USERNAME> y <PASSWORD>       |               |              |             |
|                  |                                                                        | 3. Haz clic en el enlace de publicaciones (posts)               |               |              |             |
|                  |                                                                        | 4. Haz clic en el botón de nueva publicación                    |               |              |             |
|                  |                                                                        | 5. Introducir título inicial "Título desde Kraken error"        |               |              |             |
|                  |                                                                        | 6. Guardar como borrador                                        |               |              |             |
|                  |                                                                        | 7. Editar el borrador, añadir contenido en markdown             |               |              |             |
|                  |                                                                        | 8. Cambiar título a "Título desde Kraken 3"                     |               |              |             |
|                  |                                                                        | 9. Publicar y confirmar                                         |               |              |             |
|                  |                                                                        | 10. Validar título y contenido en publicación                   |               |              |             |
| Eliminar Post    | Eliminar un post publicado en la versión 4.5                           | 1. Navegar a la página <URLBASE>                                | Harold        | 4            | Kraken      |
|                  |                                                                        | 2. Iniciar sesión en Ghost usando <USERNAME> y <PASSWORD>       |               |              |             |
|                  |                                                                        | 3. Crear un post con el título "Publish post and deleted"       |               |              |             |
|                  |                                                                        | 4. Publicar el post                                             |               |              |             |
|                  |                                                                        | 5. Eliminar y confirmar la eliminación                          |               |              |             |
|                  |                                                                        | 6. Verificar que ya no existe el post                           |               |              |             |
| Crear Post       | Crear un Post con contenido HTML                                       | 1. Navegar a la página <URLBASE>                                | Harold        | 9            | Kraken      |
|                  |                                                                        | 2. Iniciar sesión en Ghost usando <USERNAME> y <PASSWORD>       |               |              |             |
|                  |                                                                        | 3. Crear un post con el título "Post para HTML"                 |               |              |             |
|                  |                                                                        | 4. Añadir una tarjeta HTML con <h2>Prueba texto en post</h2>    |               |              |             |
|                  |                                                                        | 5. Publicar el post                                             |               |              |             |
|                  |                                                                        | 6. Validar que contiene el título y el contenido en HTML        |               |              |             |





