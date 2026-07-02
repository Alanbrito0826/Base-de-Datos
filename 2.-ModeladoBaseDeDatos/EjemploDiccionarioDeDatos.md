# Diccionario de Datos de la Base de Datos  

1. Información General

| Elemento | Valor |
| :--- | :--- |
| Proyecto | Sistema de Control Escolar |
| Versión | 1.1 |
| Fecha | Junio 2026 |
| Elaboró | Est. Alan Santiago Arce |
| SGBD | SQLServer |

---

2. Descripción del Sistema Gestor de Base de Datos

El Sistema administra

- Carreras
- Alumnos
- Profesores
- Materias
- Gupos
- Inscripciones

Permite controlar la oferta educativa y la inscripcion de los estudiantes

---

3. Catalogo de REstricciones Utilizadas

| Código | Significado |
| :--- | :--- |
| PK | Primary Key |
| FK | Foreign Key |
| NN | Not Null |
| U | Unique |
| AI | Auto Increment |
| CH | Check |
| DF | Default |

---

4. Diccionatio de Datos

**Tabla:** Carrera

**Descripcion: ** _Almacena las carreras ofertadas por la universidad_

| Campo | Tipo | Longitud | Restriccion | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| id_carrera | INT | - | PK, AI, NN | Identificador único de la carera |
| nombre | VARCHAR | 100 | UQ, NN | Nombre de la carrera |
| duracion_cuatrimestre | INT | - | NN, CK,(>0) | Duracion del cuatrimestre |


---


**Tabla:** Alumno

**Descripcion: ** _Almacena la informacion de los estudiantes_

| Campo | Tipo | Longitud | Restriccion | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| id_alumno | INT | - | PK, AI, NN | Identificador único del alumno |
| matricula | VARCHAR | 10 | UQ, NN | Matricula institucional |
| nombre | VARCHAR | 50 | NN | Nombre del estudiante |
| apellido_paterno | VARCHAR | 50 | NN | Apellido paterno |
| apellido Materno | VARCHAR | 50 | Null | Apellido materno |
| correo | VARCHAR | 100 | UQ, NN | Correo institucional |
| fecha_nacimiento | DATE | - | NN | Fecha de nacimiento |
| id_carrera | INT | 50 | FK, NN |  |

---

5. Relaciones

| Realción | Cardinalidad | Descripcion |
|:----------|:---------:|----------:|
| Carrera -> Alumno | 1:N | Una carrera tiene muchos alumnos |
| Carrera -> Materia | 1:N | Una carrera tiene muchas materias |
| Profesor -> Grupo | 1:N | Un alumno puede tener varias inscipciones |
| ALumno -> Inscipcion | 1:N | Un alumnos puede tener varias inscripciones |
| Grupo -> Inscripcion | 1:N | Un grupo puede tener muchos alumnos |

---

6. Matriz de Claves Foráneas


| Tabla | Campo FK | Referencia |
|:----------|:---------:|----------:|
| Alumno | id_carrera | Carrera (id_carrera) |
| Materia | id_carrera | Carrera (id_carrera) |
| Grupo | id_profesor | Profesor (id_profesor) |
| Grupo | id_materia | Materia (id_materia) |
| Inscripción | id_alumno | Alumno (id_alumno) |
| Inscripción | id_grupo | Grupo (id_grupo) |

___


7. Integridad Referencial

| Regla | Descripción |
| :--- | :--- |
| IR-01 | No se puede registrar un alumno con una carrera inexistente |
| IR-012| No se puede crear un grupo para una materia inexistente |
| IR-03 | No se puede crear un grupo para un profesor inexisten |

___

8. Reglas del Negocio

| Código | Regla |
| :--- | :--- |
| RN-01 | Un alumno pertenece solo a una sola carrera |
| RN-02 | Una carrera puede tener muchos alumnos |
| RN-03 | Una carrera puede tener muchas materias |