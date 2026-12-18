# Código para WordPress

Aquí reúno ejemplos de PHP que utilizo para explicar cómo adaptar WordPress y sus extensiones. Cada archivo aborda una tarea concreta. En la cabecera encontrarás el enlace al artículo cuando esté disponible.

| Colección | Archivos | Un ejemplo para empezar |
|---|---:|---|
| [WordPress](WordPress/) | 23 | [Excluir la entrada actual de una consulta](WordPress/wp-wpquery-excluir-post-actual.php) |
| [WooCommerce](WooCommerce/) | 68 | [Cambiar el título de las pestañas de producto](WooCommerce/woo-cambiar-titulo-pestanas-producto.php) |
| [Advanced Custom Fields](Advanced%20Custom%20Fields/) | 7 | [Crear una página de opciones](Advanced%20Custom%20Fields/acf-crear-pagina-opciones-super-basica.php) |
| [WPML](WPML/) | 1 | [Crear entradas y asociar sus traducciones](WPML/wpml-crear-posts-y-traduccion-con-codigo.php) |

## Cómo utilizar los ejemplos

1. Abre el archivo que corresponda a tu caso y comprueba qué extensiones y funciones necesita.
2. Adapta los identificadores, las URL y los tipos de contenido a tu proyecto.
3. Prueba el fragmento por separado en una instalación de desarrollo con datos de prueba. Comprueba el resultado con tus versiones de PHP, WordPress y los plugins.

**Antes de ejecutar código que modifica datos**, revisa cada operación. Algunos ejemplos eliminan entradas, alteran pedidos o programan tareas recurrentes. El de WPML programa la creación diaria de contenido. Evita cargar la colección completa como un plugin.

[Más ejemplos](https://gist.github.com/Oscar-Abad-Folgueira) · [Mi web](https://www.oscarabadfolgueira.com)
