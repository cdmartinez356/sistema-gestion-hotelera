# Sistema de Gestión Hotelera

Proyecto académico de bases de datos relacionales desarrollado en
PostgreSQL, orientado a la gestión de las operaciones administrativas
y comerciales de un hotel.

El proyecto integra modelado relacional, consultas SQL, automatización
de reglas de negocio y control de acceso mediante roles y permisos.

## Tecnologías utilizadas

- PostgreSQL
- SQL
- PL/pgSQL
- pgAdmin 4
- Google Looker Studio

## Funcionalidades

- Gestión de huéspedes y empleados.
- Administración de habitaciones y tarifas.
- Registro y control de reservas.
- Validación de disponibilidad y capacidad de habitaciones.
- Registro de pagos y métodos de pago.
- Administración de servicios hoteleros.
- Consultas y reportes financieros.
- Control de acceso mediante roles y permisos.
- Visualización y análisis de datos mediante un dashboard interactivo.

## Características técnicas

| Componente | Cantidad |
|---|---:|
| Tablas relacionales | 13 |
| Consultas simples | 20 |
| Consultas JOIN | 15 |
| Consultas GROUP BY | 10 |
| Subconsultas | 5 |
| Vistas | 5 |
| Funciones | 8 |
| Procedimientos almacenados | 2 |
| Triggers | 5 |
| Roles de acceso | 3 |

## Integridad de los datos

El sistema implementa mecanismos para garantizar la consistencia
de la información:

- Claves primarias y foráneas.
- Restricciones CHECK, UNIQUE y NOT NULL.
- Índices únicos parciales.
- Validación de fechas de reserva.
- Prevención de reservas superpuestas.
- Control de capacidad máxima por habitación.
- Validación y protección del titular de cada reserva.
- Manejo de excepciones y transacciones.

## Roles y permisos

| Rol | Permisos |
|---|---|
| Administrador | Consulta y modificación de datos |
| Recepción | Consulta de habitaciones y huéspedes asociados a reservas |
| Caja | Consulta de pagos confirmados y consumos |

## Estructura del repositorio

    sistema-gestion-hotelera/
    ├── Documentacion.pdf
    ├── Presentacion.pdf
    ├── Sistema_Hotelero.sql
    └── README.md

## Instalación y ejecución

1. Instalar PostgreSQL.
2. Crear una base de datos vacía dedicada al proyecto.
3. Abrir el archivo `Sistema_Hotelero.sql` desde pgAdmin
   o un cliente compatible con PostgreSQL.
4. Ejecutar el script con un usuario que disponga de los
   permisos necesarios para crear tablas, funciones y roles.
5. Verificar los resultados mediante las consultas incluidas.

El script incluye la creación de la estructura, inserción de
datos de ejemplo, consultas, funciones, procedimientos,
triggers y configuración de permisos.

## Dashboard y visualización de datos

El proyecto incorpora un dashboard desarrollado en Google Looker
Studio para facilitar el análisis visual de la información del
sistema hotelero mediante gráficos e indicadores.

Su objetivo es transformar los datos almacenados en información
visual que facilite el seguimiento de las operaciones y la toma
de decisiones.

**[Explorar dashboard interactivo](https://datastudio.google.com/reporting/c27512ed-2e32-46cb-ba35-93aa321e6847)**

## Documentación

- [Documentación técnica](./Documentacion.pdf)
- [Presentación del proyecto](./Presentacion.pdf)
- [Script SQL completo](./Sistema_Hotelero.sql)

## Consideraciones de seguridad

Este proyecto tiene fines académicos y demostrativos.
Los registros y credenciales de ejemplo no están destinados
a utilizarse en entornos de producción.

Se recomienda ejecutar el script en una base de datos aislada,
ya que modifica los permisos del esquema public.

## Contexto académico

Proyecto desarrollado en el contexto de la carrera de Ingeniería
en Sistemas de la Universidad de Sonsonate, El Salvador.

Su propósito es aplicar conocimientos de diseño de bases de datos,
integridad referencial, programación SQL, automatización de procesos
y seguridad mediante roles y permisos.
