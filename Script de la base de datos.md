```
#!sql

SET AUTOCOMMIT = 0;
START TRANSACTION;

CREATE DATABASE IF NOT EXISTS `paciente` DEFAULT CHARACTER SET latin1 COLLATE latin1_swedish_ci;
USE `paciente`;

CREATE TABLE `paciente` (
  `id` bigint(20) UNSIGNED NOT NULL,
  `nombre` varchar(250) DEFAULT NULL,
  `apellido` varchar(250) DEFAULT NULL,
  `fechanac` varchar(20) DEFAULT NULL,
  `dni` varchar(10) DEFAULT NULL,
  `hash` varchar(250) DEFAULT NULL,
  `fotohumano` mediumblob,
  `fotodocumento` mediumblob,
  `desconocido` varchar(10) DEFAULT NULL,
  `huellaAdmision` mediumblob,
  `hullaAdmisionTipo` varchar(11) DEFAULT NULL,
  `matchhuellaadmision` varchar(11) DEFAULT NULL,
  `pulgarderecho` mediumblob,
  `pulgarizquierdo` mediumblob,
  `indicederecho` mediumblob,
  `indiceizquierdo` mediumblob,
  `medioderecho` mediumblob,
  `medioizquierdo` mediumblob,
  `anularderecho` mediumblob,
  `anularizquierdo` mediumblob,
  `meniqueizquierdo` mediumblob,
  `meniquederecho` mediumblob
) ENGINE=InnoDB DEFAULT CHARSET=latin1 KEY_BLOCK_SIZE=16 ROW_FORMAT=COMPRESSED;

ALTER TABLE `paciente`
  ADD PRIMARY KEY (`id`) KEY_BLOCK_SIZE=8,
  ADD UNIQUE KEY `id` (`id`) KEY_BLOCK_SIZE=8;

ALTER TABLE `paciente` ADD `nhc` VARCHAR(20) NULL DEFAULT NULL AFTER `dni`, ADD `obvservacionesalta` LONGTEXT NULL DEFAULT NULL AFTER `nhc`;

ALTER TABLE `paciente` ADD `obvservacioneshuella` LONGTEXT NULL DEFAULT NULL AFTER `meniquederecho`;

ALTER TABLE `paciente`
  MODIFY `id` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=1000;COMMIT;


CREATE TABLE `user` (
  `uid` bigint(20) UNSIGNED NOT NULL,
  `nombre` varchar(255) NOT NULL,
  `password` varchar(255) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;


INSERT INTO `user` (`uid`, `nombre`, `password`) VALUES
(1, 'admin', 'root'),
(2, 'admision', 'admision'),
(3, 'guardia', 'guardia');

ALTER TABLE `user`
  ADD UNIQUE KEY `uid` (`uid`);

ALTER TABLE `user`
  MODIFY `uid` bigint(20) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=4;
```