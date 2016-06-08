`UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion` ,'Ã¡','á');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion` ,'Ã¤','ä');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion` ,'Ã©','é');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion` ,'í©','é');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion` ,'Ã³','ó');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion` ,'íº','ú');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion` ,'Ãº','ú');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion` ,'Ã±','ñ');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion` ,'í‘','Ñ');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion` ,'Ã','í');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion` ,'â€“','–');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion`,'â€™','\'');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion`,'â€¦','...');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion`,'â€“','-');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion`,'â€œ','"');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion`,'â€','"');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion`,'â€˜','\'');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion`,'â€¢','-');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion`,'â€¡','c');
UPDATE `ubicacionpropiedad` SET `nombre_ubicacion` = REPLACE(`nombre_ubicacion` ,'Â','');

ALTER TABLE `ubicacionpropiedad` ADD INDEX (`id_ubica`);

ALTER TABLE `propiedad` ADD INDEX (`id_ubica`);
ALTER TABLE `propiedad` ADD INDEX (`id_prop`);
ALTER TABLE `propiedad` ADD INDEX (`id_tipo_prop`);`
