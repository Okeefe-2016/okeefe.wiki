`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion ,'Ã¡','á');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion ,'Ã¤','ä');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion ,'Ã©','é');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion ,'í©','é');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion ,'Ã³','ó');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion ,'íº','ú');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion ,'Ãº','ú');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion ,'Ã±','ñ');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion ,'í‘','Ñ');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion ,'Ã','í');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion ,'â€“','–');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion,'â€™','\'');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion,'â€¦','...');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion,'â€“','-');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion,'â€œ','"');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion,'â€','"');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion,'â€˜','\'');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion,'â€¢','-');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion,'â€¡','c');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion ,'Â','');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion ,'í“','Ó');`

`UPDATE ubicacionpropiedad SET nombre_ubicacion = REPLACE(nombre_ubicacion ,'íš','Ú');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'íš','Ú');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'í“','Ó');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'Ã¤','ä');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'Ã¡','á');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'Ã©','é');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'í©','é');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'í‰','é');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'Ã³','ó');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'íº','ú');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'Ãº','ú');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'Ã±','ñ');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'í‘','Ñ');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'Ã','í');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'â€“','–');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido,'â€™','\'');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido,'â€¦','...');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido,'â€“','-');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido,'â€œ','"');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido,'â€','"');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido,'â€˜','\'');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido,'â€¢','-');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido,'â€¡','c');`

`UPDATE propiedad_caracteristicas SET contenido = REPLACE(contenido ,'Â','');`

`ALTER TABLE ubicacionpropiedad ADD INDEX (id_ubica);`

`ALTER TABLE propiedad ADD INDEX (id_ubica);`

`ALTER TABLE propiedad ADD INDEX (id_prop);`

`ALTER TABLE propiedad ADD INDEX (id_tipo_prop);`

`ALTER DATABASE `okeefe_abm` CHARACTER SET utf8 COLLATE utf8_unicode_ci;`

`ALTER TABLE `propiedad_caracteristicas` CONVERT TO CHARACTER SET utf8 COLLATE utf8_unicode_ci;`

`ALTER TABLE `ubicacionpropiedad` CONVERT TO CHARACTER SET utf8 COLLATE utf8_unicode_ci;`

