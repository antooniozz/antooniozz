# Hola, soy Antonio

**Desarrollador backend y administrador de bases de datos.**

3 años de experiencia con PHP (Symfony y Laravel) y PostgreSQL.

## Proyectos

### [pgsalto](https://github.com/antooniozz/pgsalto)

**Descubre qué se va a romper antes de subir de versión de PostgreSQL.** Revisa la base de datos y el código del proyecto, señala la línea afectada y explica cómo arreglarla.

<a href="https://github.com/antooniozz/pgsalto"><img src="https://raw.githubusercontent.com/antooniozz/pgsalto/main/docs/img/informe.png" width="600" alt="Informe de pgsalto con los cambios encontrados"></a>

**Cómo está hecho**

- **Reglas separadas del código:** 172 cambios de PostgreSQL, de la versión 13 a la 19, descritos en YAML. Añadir una versión es añadir un archivo.
- **Solo lectura:** analiza el servidor con límites de tiempo y no ejecuta ningún cambio.
- **Medido con actualizaciones reales:** detectó 60 de 73 cambios (82 %) en bases que no se habían usado para escribir las reglas.
- **Más de 700 pruebas automáticas,** también contra PostgreSQL de verdad, con cada cambio.
- **Un solo archivo para Linux:** se publica con cada versión y no hay que instalar nada más.

| Parte | Herramientas |
|---|---|
| Programa | Python, psycopg, Jinja2, YAML |
| Base de datos | PostgreSQL, PL/pgSQL, `pg_upgrade` |
| Pruebas | pytest, Ruff, Docker Compose |
| Publicación | GitHub Actions, binarios para x86_64 y ARM |

### [Chivato](https://github.com/antooniozz/Chivato)

**Encuentra contraseñas y claves olvidadas en tu PC con Windows y te ayuda a arreglarlo.** Está explicado para quien no sabe nada de seguridad.

<a href="https://github.com/antooniozz/Chivato"><img src="https://raw.githubusercontent.com/antooniozz/Chivato/main/docs/img/resultados.png" width="300" alt="Avisos de Chivato separados por gravedad"></a>

**Cómo está hecho**

- **Sin librerías externas:** un programa que lee tus claves no debería pedirte que te fíes de otros veinte.
- **Las claves no se guardan,** ni cifradas. Se vuelven a leer del archivo solo cuando hacen falta.
- **Rápido sin molestar:** reparte la búsqueda en hasta 4 procesos de baja prioridad que se pueden cancelar al momento.
- **Preparado para archivos con trampa:** ZIP gigantes, archivos dañados o repositorios manipulados no detienen la búsqueda.
- **148 pruebas automáticas** en Windows con cada cambio.

| Parte | Herramientas |
|---|---|
| Programa | Python, Tkinter, multiproceso |
| Sistema | Windows, PowerShell, Git |
| Datos | Listas públicas de paquetes peligrosos de OSV y OpenSSF |
| Pruebas | unittest, Ruff, GitHub Actions |

## Con qué trabajo

- **Lenguajes:** PHP, Java, Python, SQL, PL/pgSQL, JavaScript, C++, Bash, PowerShell
- **Backend y web:** Symfony, Laravel, React, HTML, CSS
- **Bases de datos:** PostgreSQL, Oracle, SQL Server, MySQL, MariaDB, MongoDB
- **Datos y búsqueda:** Apache Airflow, Apache Solr
- **Herramientas:** Docker, Git, GitHub Actions, Nginx, Linux, Jira, Scrum

## Contacto

[LinkedIn](https://www.linkedin.com/in/antonio-hern%C3%A1ndez-garc%C3%ADa-9b570533a)
