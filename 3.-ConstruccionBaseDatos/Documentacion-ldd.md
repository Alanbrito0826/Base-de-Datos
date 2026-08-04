# Construccíón de Base de Datos con Lenguaje SQL

EL lenguaje SQL (Structure Query Lenguaje), se divide en cinco grandes categorias

1. DDL (Data Definition Lenguaje)
2. DML (Data Manmipulation Language)
3. DQL (Data Query Lenguaje)
4. DCL (Data Control Lenguaje - Control Permiso) - GRANT, REVOKE
5. TCL (TRansaction Constrol Lenguage - Controla Transacciones) - BEGING TRANSACTION, COMMIT.ROLLBACK, SAVEPOINT

## SQL -DDL

**Lenguaje de Definición de Datos**

Se utiliza para **Crear y modificar la estructura** de una base de datos

- _Base de Datos_
- _Tablas_
- _REstricciones_
- Vistas
- Indices
- Esquemas
- Store Preocedures
- Functions
- Triggers


| Comando | Funcion |
| :--- | :--- |
| CREATE | Crea objetos de la base de datos |
| ALTER | Modifica objetos de la base de datos |
| DROP | Elimina objetos de la base de datos |
| TRUNCATE | Vacia un tabla |
| RENAME | Renombrar objetos (Segun el SGBD) |

## SQL-DML

**Lenguaje de manipulacion de datos

Sirve para **trabajar con la informacion almacenada**
con este lenguaje no se cambia la estructura, si no los registros

**Comandos principales**

| Comando | Funcion |
| :--- | :--- |
| INSERT | Inserta registros |
| UPDATE | Actualiza registros |
| DELETE | Elimina registros |

## SQL-DQL

Su funcion es **consultar infromacion**

Este es probablemente el grupo mas utilizado

**Comandos Principales**

| Comando | Funcion |
| :--- | :--- |
| SELECT | Consultar informacion |


Generalmente se cambia con:

- WHERE
- ORDER BY
- GROUP BY
- HAVING
- JOIN (LEFT, INNER, FULL, COSS)
- DISTINCT
- TOP/LIMIT
- Funciones de agregado (SUM, AVG, MIN, MAX, COUNT)
- Window Function (Funciones de venta)

## Nomenclatura para la contrucción de las base de datos (Snake case)

La nomenclatura o convención que más se recomienda hoy si se busca una nomenclatura moderna, portable y alineada con buenas prácticas de distintos motores de base de datos.

La razón que es de la forma consistente en **SQL SERVER, MYSQL o MARIADB** y especificamente en **POSTGRESQL**, donde los identificadores sin commillas se convierten automáticamente a minusculas con **snake_case** evitas problemas de mayúsculas y haces que las consultas seas más legibles.

| Objeto | Convención | Ejemplo |
| :--- | :---: | :--- |
| Base de Datos | snake_case | control_escolar |
| Esquema | snake_case | ventas, rh, seguridad |
| Tabla | Singular en snake_case | cliente, pedido, detalle pedido |
| Columna | snake_case | cliente_id, fecha_registro, correo_electronico |
| PK | <tabla>_is | cliente_id, producto_id |
| FK | Igual que la PK referencial | cliente_id, producto_id |
| Tabla Puente | <tabla1>_<tabla> | alumno_curso, producto_proveedor |

## Nombrar las Restricciones

- pk_cliente
- fk_pedido_cliente
- uq_cliente_correo_electronico
- ck_producto_precio
- df_cliente_actico
- ix_pedido_fecha

**Prefijos**
- pk (Primary Key)
- fk (Foreign Key)
- uq (Unique)
- ck (check)
- df (default)
- ix (index)