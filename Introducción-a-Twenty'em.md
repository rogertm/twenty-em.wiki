## ¿Qué es Twenty'em?
Twenty'em es un theme/framework para WordPress creado espesíficamente para el desarrollo de Child Themes, que gracias a la gran variedad de opciones de configuración que posee y su API de Desarollo, puede ser usado tanto para proyectos sencillos como para proyectos de gran envergadura.

## Instalación
Twenty'em se instala como cualquier otro theme de WordPress. Para ello debes descargar [la última versión](https://github.com/rogertm/twenty-em/archive/master.zip) de este software, descompactar el archivo .zip y copiar su contenido en el directorio `/wp-content/themes/` de tu instalación de WordPress. O bien subirlo usando el instalador de themes de WordPress.

O bien puedes clonar el repositorio directamente de GitHub:

`$ git clone https://github.com/rogertm/twenty-em.git`

## Panel de Administración
Twenty'em ofrece un panel de administración desde el que podrás configurar la estructura de tu sitio con un mínimo de esfuerzo.

Desde este panel podrás acceder a la ayuda, donde esbozamos rápidamente cómo accionar en cada caso y para qué sirve cada opción.

El manejo de esta panel de administración es muy fácil e intuitivo, en caso de que cada panel de opciones tenga sub-opciones, que permitan varios comportamientos para un mismo módulo, entonces se elegirá el indicado accionando la pestaña que activará dicha sub-opción.

Una vez configuradas todas las opciones, deberás hacer clic en Guardar Cambios para salvar toda la configuración que has hecho.

## Copia de Seguridad
Una vez hechas todas las configuraciones en el Panel de Administración de Twenty'em podrás exportar un archivo `.txt` que luego podrás usar para importar dichas configuraciones en caso de que necesites restaurar todo el set de opciones. O incluso, configurar otro sitio hecho con Twenty'em.

Para ello debes acceder a Twenty'em > Respaldo, donde encontrarás nuestro Administrador de Respaldo, un asistente bien sencillo de usar.

### Exportar
Puedes exportar la configuración con el objetivo de restaurarla nuevamente, o copiarla en otro sitio. Si un Child Theme o Plugin hace un merge de sus configuraciones en la opción `t_em_theme_options` de la tabla `wp_options` en la Base de Datos, esas opciones serán exportadas también en el mismo archivo `.txt`.

Las opciones serán exportadas en un archivo denominado `t-em-backup-` seguido por la fecha y el tiempo en que ha sido exportado. Ej: `t-em-backup-Ymd-His.txt`.

### Importar
Puedes importar archivos previamente exportados, esto actualizará la opción `t_em_theme_options` en la tabla `wp_options` en la Base de Datos.

**Importante:** Solo archivos generados a través del Twenty'em Administrador de Respaldo podrán ser importados nuevamente. **Esta acción no puede ser deshecha**.

## Softwares de terceros
Twenty'em usa para su funcionamiento softwares de terceros. A continuación listamos brevemente estos softwares, lo que brindará a los desarrolladores mayores posibilidades a la hora de crear sus propios proyectos basados en este framework.
* [Bootstrap](http://getbootstrap.com/)
* [Less.php](http://lessphp.gpeasy.com/)
* [IcooMoon](https://icomoon.io/)
