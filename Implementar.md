# Modelo entidad relación 
(https://ibb.co/D477HRY)
# Base de Datos
--###  phpMyAdmin SQL Dump
-- version 4.8.4
-- https://www.phpmyadmin.net/
--
-- Host: bwbbk8tyccggy5yxhwtu-mysql.services.clever-cloud.com:3306
-- Generation Time: Nov 24, 2020 at 04:17 AM
-- Server version: 8.0.15-5
-- PHP Version: 7.2.34

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `bwbbk8tyccggy5yxhwtu`
--

-- --------------------------------------------------------

--
-- Table structure for table `tblcandidato`
--

CREATE TABLE `tblcandidato` (
  `cargo` varchar(50) DEFAULT NULL,
  `apellidos` varchar(40) DEFAULT NULL,
  `nombre` varchar(40) NOT NULL,
  `tarjeton` int(2) NOT NULL,
  `imagen` text,
  `votos` int(10) DEFAULT NULL,
  `id` int(10) UNSIGNED NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `tblcandidato`
--

INSERT INTO `tblcandidato` (`cargo`, `apellidos`, `nombre`, `tarjeton`, `imagen`, `votos`, `id`) VALUES
('Contralor', 'Cardenas', 'Isabela', 10, 'G.png', 2, 1),
('Contralor', 'Ceballos', 'Laura ', 20, 'V.png', 0, 2),
('Personero', 'Nieto', 'Santiago', 3, 'S.png', 1, 3),
('Personero ', 'Lujan ', 'Juan Camilo ', 1, 'J.png', 0, 4),
('Personero ', 'Gomez', 'Estefania ', 2, 'M.png', 0, 5);

-- --------------------------------------------------------

--
-- Table structure for table `tblusuario`
--

CREATE TABLE `tblusuario` (
  `documento` varchar(10) NOT NULL,
  `nombre` varchar(40) NOT NULL,
  `clave` varchar(200) CHARACTER SET utf8 COLLATE utf8_general_ci NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `tblusuario`
--

INSERT INTO `tblusuario` (`documento`, `nombre`, `clave`) VALUES
('11111', 'Maria Camila Ortiz Herrera', '9999'),
('1234', 'Camila', 'test'),
('3432', 'Santiago', 'dadas');

-- --------------------------------------------------------

--
-- Table structure for table `tblvotacion`
--

CREATE TABLE `tblvotacion` (
  `id` int(11) NOT NULL,
  `documento` varchar(10) DEFAULT NULL,
  `tarj_contralor` int(2) DEFAULT '0' COMMENT '0: voto en blanco',
  `tarj_personero` int(2) DEFAULT '0' COMMENT '0: voto en blanco',
  `apellidos` varchar(40) DEFAULT NULL,
  `nombre` varchar(40) NOT NULL,
  `fecha` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Indexes for dumped tables
--

--
-- Indexes for table `tblcandidato`
--
ALTER TABLE `tblcandidato`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `tblusuario`
--
ALTER TABLE `tblusuario`
  ADD PRIMARY KEY (`documento`),
  ADD UNIQUE KEY `documento` (`documento`);

--
-- Indexes for table `tblvotacion`
--
ALTER TABLE `tblvotacion`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `documento` (`documento`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `tblcandidato`
--
ALTER TABLE `tblcandidato`
  MODIFY `id` int(10) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=6;

--
-- AUTO_INCREMENT for table `tblvotacion`
--
ALTER TABLE `tblvotacion`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=123541;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
