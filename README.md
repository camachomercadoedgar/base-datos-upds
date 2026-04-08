
"# base-de-datos-upds" 

SISTEMA DE GESTIÓN ACADÉMICA

Descripción del Proyecto
Este proyecto corresponde a un Sistema de Gestión Académica diseñado para administrar la información de una institución educativa. Permite gestionar estudiantes, docentes, materias, cursos e inscripciones, asegurando la integridad de los datos mediante un modelo relacional bien estructurado.

El sistema fue desarrollado como parte de la materia Base de Datos Avanzada (Gestión 2025).

Objetivos

Registrar y consultar información de estudiantes y docentes
Gestionar materias y cursos académicos
Controlar las inscripciones de estudiantes
Garantizar la integridad referencial
Realizar migración de base de datos entre MySQL y SQL Server

Alcance

El sistema cubre:

Registro de estudiantes y docentes
Gestión de materias
Creación de cursos
Inscripción de estudiantes en cursos

No incluye:

Módulo de calificaciones
Comunicación interna

Modelo de Base de Datos

El sistema está compuesto por 5 tablas principales:

Estudiantes: Información de estudiantes
Docentes: Información de docentes
Materias: Catálogo de materias
Cursos: Relación entre docentes y materias
Inscripciones: Registro de estudiantes en cursos

Relaciones

Un docente puede dictar varios cursos
Una materia puede estar en varios cursos
Un estudiante puede tener múltiples inscripciones

Restricciones

El email de estudiantes debe contener “@”
El salario de docentes debe ser mayor a 0
Los créditos de materias deben ser mayores a 0
Integridad referencial mediante claves foráneas

Funcionalidades SQL Implementadas

Índice
Se creó un índice sobre el campo nombre en la tabla Estudiantes para mejorar el rendimiento de búsqueda.

Vista
Se creó una vista que muestra el nombre del estudiante y la materia en la que está inscrito, utilizando JOIN entre varias tablas.

Subconsulta
Se implementó una subconsulta para obtener los estudiantes que tienen al menos una inscripción.

Tecnologías Utilizadas

MySQL 8+ (Sistema origen)
SQL Server 2016+ (Sistema destino)
SQL (DDL y DML)
Git (control de versiones)

Migración de Base de Datos

MySQL (Origen):

Uso de AUTO_INCREMENT
Tipo VARCHAR
Uso de DECIMAL(10,2)
Restricciones CHECK

SQL Server (Destino):

Uso de IDENTITY(1,1)
Tipo NVARCHAR
Uso de GO para separar bloques
Tipo BIT para datos booleanos

Problemas y Soluciones

Error con caracteres especiales: se solucionó usando NVARCHAR
AUTO_INCREMENT no reconocido: se reemplazó por IDENTITY
Error en CREATE VIEW: se añadió GO
Restricciones CHECK: se utilizó SQL Server 2016 o superior
Error en claves foráneas: se corrigió el orden de creación de tablas

Estructura del Proyecto

upds-gestion-academica/

scripts/
mysql.sql
sql_server.sql
capturas/
mysql_tablas.png
mysql_datos.png
sqlserver_tablas.png
sqlserver_validacion.png
informe/
informe_examen.pdf
README.md

Instalación y Uso

MySQL:

Crear base de datos
Seleccionarla
Ejecutar el script mysql.sql

SQL Server:

Crear base de datos
Usar la base de datos
Ejecutar el script sql_server.sql

Validaciones Realizadas

Creación correcta de tablas
Inserción de datos
Funcionamiento de la vista
Ejecución de subconsultas
Validación de restricciones
Prueba del índice

Conclusiones

El proyecto permitió aplicar conocimientos de diseño, implementación y migración de bases de datos relacionales.

Se evidenciaron diferencias importantes entre MySQL y SQL Server, principalmente en el manejo de autoincremento, tipos de datos y sintaxis.

También se demostró el uso de herramientas avanzadas como índices, vistas y subconsultas para mejorar el rendimiento y la organización del sistema.

Autor
Estudiante de Ingeniería en Sistemas
Universidad Privada Domingo Savio (UPDS)
Gestión 2025