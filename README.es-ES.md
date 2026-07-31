

CSV2Kanboard
==============

Un script de PHP rápido y sencillo para importar archivos CSV en Kanboard (http://kanboard.net/). Hasta que tengamos importación nativa de CSV en Kanboard mismo.

## Qué hace
- Crea tareas en Kanboard a partir de un archivo CSV. Útil para la creación masiva de tareas.
- Crea tareas en múltiples proyectos, carriles (swimlanes), con diferentes códigos de color... lo que permita la API de Webhook de Kanboard.
- Soporta campos durante la creación: project_id, title, description, color_id, owner_id, column_id

## Requisitos previos

- PHP 5.x. Probado en PHP 5.5+
- Probado con la versión **1.0.12**, y la rama de **desarrollo más reciente de Kanboard**.

## Uso

1. Descarga y coloca el archivo csv2kanboard.php en algún lugar.
2. **IMPORTANTE**: Debes configurar la URL del webhook de Kanban. Obténla desde http://<kanboard_url>/?controller=config&action=webhook. Puedes establecerla en uno de estos archivos:
    - Un archivo con el nombre `.csv2kanboard` en el mismo directorio. Simplemente pégala en el archivo y asegúrate de que sea la primera línea.
    - Abre `csv2kanboard.php` y establécela en la línea 7. Esto se anulará si se indica en el archivo `.csv2kanboard`.
3. Ejecuta `php csv2kanboard.php <filename>`. Debes pasar como argumento el nombre de un archivo delimitado por comas.

**Ejemplo de línea de comandos:**

`php csv2kanboard.php sample.csv`

*Nota: Se incluye un archivo de datos de ejemplo. Puedes probar con él -o- comenzar a crear tu lista de tareas a partir de él.*

El CSV debe estructurarse de la siguiente manera:

- Se asume que la primera línea es un encabezado y se omite.
- Las columnas deben estar en este orden: project_id, title, description, color_id, owner_id, column_id
- **Campos obligatorios:**
- project_id: Si no se proporciona, se omitirá la fila
- title: Si no se proporciona, se omitirá la fila
- *[consejo: Estos se pueden usar para ignorar una línea. Por ejemplo, si deseas omitir ciertas líneas (usadas como identificador de sección o encabezado), deja cualquiera de ellos en blanco.]*
- **Valores de campos opcionales:**
- description: Puede contener sintaxis markdown
- color_id: yellow, blue, green, purple, red, orange y grey. Predeterminado yellow. **Cualquier otro valor creará la tarea con fondo blanco. Pero luego siempre puedes cambiarlo**
- owner_id: Id numérico del propietario. Predeterminado no asignado
- column_id: Id numérico de la columna. Por defecto, la primera columna del tablero. Si el id de columna no pertenece a este proyecto, **no se crea la tarea y no se muestra ningún error**
- category_id: Id numérico de la categoría
- Las líneas en blanco se ignoran. 

 ## Consejos para la solución de problemas
 
* Si dice 'Not Authorized', significa que el token no es válido.
* La URL del webhook se puede verificar desde el navegador. Consulta esta URL desde el navegador, está bien si recibes un mensaje de FAILED. Si ves 'Not Authorized', entonces no es correcta.
