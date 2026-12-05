# Guía de Análisis y Primera Ejecución — MDG Cibersegura

Este documento resume el análisis técnico del proyecto **MDG Cibersegura** (arquitectura, dependencias, base de datos y estado actual del entorno) y detalla los pasos necesarios para ejecutarlo por primera vez en Ubuntu usando **MySQL** y conectarte posteriormente desde **MySQL Workbench**.

---

## 1. Análisis rápido del proyecto

### Arquitectura y tecnologías
- **Backend**: Python + **Flask** (`>=3.0,<4.0`) usando el patrón *Application Factory* en [`app/__init__.py`](../app/__init__.py) y punto de entrada en [`app.py`](../app.py).
- **ORM y migraciones**: `Flask-SQLAlchemy` (`>=3.1,<4.0`), `SQLAlchemy` (`>=2.0.16,<2.1`) y `Flask-Migrate` / Alembic ([`migrations/`](../migrations)).
- **Formularios y seguridad**: `Flask-WTF` (protección CSRF en vistas web), `Flask-Login` (sesiones), `email-validator`, hashes de contraseña con Werkzeug (`scrypt`) y tokens firmados con `itsdangerous`.
- **Configuración**: [`config.py`](../config.py) carga variables de entorno desde `.env` usando `python-dotenv`.
- **Frontend**: Plantillas Jinja2 (SSR), CSS modular Vanilla (`@import` en [`app/static/css/estilos.css`](../app/static/css/estilos.css)) y JavaScript con ES Modules nativos ([`app/static/js/main.js`](../app/static/js/main.js)). **No requiere Node.js, `npm` ni pasos de compilación.**
- **Rutas principales**:
  - Web pública y aprendizaje: `/`, `/temas`, `/temas/<id>`, `/mi-progreso`, `/login`, `/registro`, `/recuperar-password`.
  - Panel administrativo: `/admin` (usuarios, contenidos, actividades y evaluaciones).
  - API REST v1: `/api/v1` (documentación JSON en `/api/v1/` y chequeo de salud en `/api/v1/salud`).
- **Base de datos (12 tablas)**: `rol`, `usuario`, `tema`, `contenido`, `actividad`, `intento_actividad`, `evaluacion`, `pregunta`, `alternativa`, `intento_evaluacion`, `respuesta`, `progreso_contenido`.
- **Pruebas**: `pytest` configurado en [`pytest.ini`](../pytest.ini) y [`tests/conftest.py`](../tests/conftest.py) (usa `sqlite:///:memory:` de forma aislada, sin afectar tu base de datos real).

### Estado actual detectado en este equipo
1. **Código limpio sin configurar aún**: no existen `.env`, `.venv/` ni `instance/`.
2. **Python 3.12.3 instalado, sin `venv`/`pip`**: el sistema tiene `/usr/bin/python3` (`3.12.3`), pero falta el paquete `python3.12-venv` (y `pip`), por lo que `python3 -m venv .venv` fallará hasta instalarlo con `apt`.
3. **MySQL Server instalado**: el equipo ya tiene **MySQL Community Server `9.7.4`** (`mysql-server` / `mysql-client` `9.7.4-1ubuntu24.04`).

---

## 2. Análisis de compatibilidad con MySQL y MySQL Workbench

**Veredicto:** **Sí**, puedes crear la base de datos en tu MySQL local (`9.7.4`), conectar la aplicación Flask a ella y administrarla/consultarla sin problema desde **MySQL Workbench**.

Sin embargo, el análisis del código reveló **5 puntos importantes** que debes tener en cuenta para que funcione a la primera:

1. **Falta el conector MySQL en `requirements.txt`:**
   - [`requirements.txt`](../requirements.txt) no incluye ningún driver de MySQL para Python/SQLAlchemy.
   - Necesitarás instalar **`pymysql`** y **`cryptography`** dentro del entorno virtual.
   - `PyMySQL` evita compilar dependencias C del sistema, y `cryptography` es obligatorio en MySQL 8/9 porque el plugin de autenticación por defecto (`caching_sha2_password`) lo exige al conectar por TCP (`127.0.0.1`).

2. **¡Cuidado! `docs/schema_mysql.sql` está desactualizado respecto al código actual:**
   - En [`docs/schema_mysql.sql`](schema_mysql.sql), la tabla `intento_actividad` **no tiene la columna `opcion_id VARCHAR(50)`**, la cual sí existe en el modelo [`IntentoActividad`](../app/models/actividades.py) y fue añadida en la migración [`78d3174ee35e_add_opcion_id_to_intento_actividad.py`](../migrations/versions/78d3174ee35e_add_opcion_id_to_intento_actividad.py). Si creas las tablas con ese archivo `.sql`, la aplicación fallará al registrar intentos en actividades y simulaciones.
   - Además, el SQL estático solo carga 4 temas sin lecciones, actividades ni evaluaciones, mientras que [`app/seeds.py`](../app/seeds.py) siembra los **8 temas completos** con lecciones, simulaciones, evaluaciones, preguntas, alternativas y usuarios.
   - **Conclusión:** en MySQL **solo debes crear el esquema/base de datos vacío** (`CREATE DATABASE ...`). Las 12 tablas y los datos iniciales deben crearse desde Flask/Alembic.

3. **Interacción entre `AUTO_CREATE_TABLES` y `flask db upgrade`:**
   - En [`config.py`](../config.py) y [`app/__init__.py`](../app/__init__.py), `AUTO_CREATE_TABLES` y `AUTO_SEED_DATA` vienen activados (`true`) por defecto.
   - Cuando ejecutas cualquier comando `flask ...`, se llama a `create_app()`. Si `AUTO_CREATE_TABLES=true`, `db.create_all()` creará las tablas *antes* de que Alembic ejecute `flask db upgrade`, provocando un error (`Table 'rol' already exists`).
   - Por ello, en los pasos de abajo usaremos el flujo limpio con migraciones (`AUTO_CREATE_TABLES=false` durante la inicialización) **o**, alternativamente, el arranque automático sin usar `flask db upgrade`.

4. **Compatibilidad del esquema ORM con MySQL `9.7.4` (`utf8mb4`):**
   - Todas las tablas, tipos (`Integer`, `String`, `Text`, `Float`, `Boolean`, `DateTime`), restricciones `UNIQUE` (por ejemplo `usuario.correo` con `VARCHAR(255)` = `1020 bytes <= 3072 bytes` en InnoDB `utf8mb4`) y consultas de los servicios en [`app/core/`](../app/core/__init__.py) son compatibles con MySQL.

5. **Usuario de MySQL en Ubuntu (`auth_socket` vs contraseña TCP):**
   - En Ubuntu, el usuario `root@localhost` de MySQL suele configurarse con `auth_socket` (entra solo con `sudo mysql` en terminal, pero **rechaza** conexiones con usuario/contraseña por TCP `127.0.0.1:3306` desde Flask o MySQL Workbench).
   - La solución limpia es crear un usuario dedicado (por ejemplo `mdg_user`) con contraseña y privilegios sobre la base de datos `mdg_cibersegura`.

---

## 3. Guía paso a paso para la primera ejecución (con MySQL)

> **Nota:** Si en algún momento quisieras probar rápidamente sin MySQL, basta con omitir `DATABASE_URL` en `.env` y el proyecto usará SQLite automáticamente en `instance/mdg_cibersegura.db`. A continuación se explica la configuración completa con **MySQL**.

### Paso 1: Instalar soporte de entornos virtuales de Python (solo la primera vez)
En Ubuntu 24.04 con Python 3.12, instala `python3.12-venv` y `python3-pip`:

```bash
sudo apt update
sudo apt install -y python3.12-venv python3-pip
```

### Paso 2: Crear el entorno virtual e instalar dependencias
Sitúate en la raíz del proyecto:

```bash
cd /mnt/514c2c8a-95c7-4d3d-b21c-23c13783a263/Proyectos/mdg-cibersegura

python3 -m venv .venv
source .venv/bin/activate

pip install --upgrade pip
pip install -r requirements.txt
pip install pymysql cryptography
```

### Paso 3: Verificar el servicio MySQL y crear la base de datos + usuario
1. Verifica que el servicio MySQL esté activo (e inícialo si está detenido):

```bash
sudo systemctl status mysql
# Si no está activo (active/running):
sudo systemctl enable --now mysql
```

2. Entra a la consola de MySQL como administrador:

```bash
sudo mysql
```

3. Dentro del prompt `mysql>`, crea la base de datos vacía y un usuario dedicado para Flask y MySQL Workbench (cambia `TuClaveSegura123!` por la contraseña que prefieras):

```sql
CREATE DATABASE IF NOT EXISTS mdg_cibersegura
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

CREATE USER IF NOT EXISTS 'mdg_user'@'localhost' IDENTIFIED BY 'TuClaveSegura123!';
CREATE USER IF NOT EXISTS 'mdg_user'@'127.0.0.1' IDENTIFIED BY 'TuClaveSegura123!';

GRANT ALL PRIVILEGES ON mdg_cibersegura.* TO 'mdg_user'@'localhost';
GRANT ALL PRIVILEGES ON mdg_cibersegura.* TO 'mdg_user'@'127.0.0.1';
FLUSH PRIVILEGES;

EXIT;
```

4. Verifica rápidamente que el nuevo usuario puede conectarse por TCP:

```bash
mysql -h 127.0.0.1 -P 3306 -u mdg_user -p mdg_cibersegura -e "SHOW TABLES;"
```

Debería pedirte la contraseña y terminar sin errores (mostrando vacío porque aún no se crean las tablas).

### Paso 4: Crear el archivo `.env`
1. Genera una clave secreta aleatoria para `SECRET_KEY`:

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

2. Copia la plantilla `.env.example` a `.env`:

```bash
cp .env.example .env
```

3. Edita `.env` con el siguiente contenido (reemplazando `SECRET_KEY` y `TuClaveSegura123!`):

```dotenv
SECRET_KEY=pega-aqui-el-valor-hex-generado
FLASK_DEBUG=1

# Conexión a tu MySQL local usando PyMySQL
DATABASE_URL=mysql+pymysql://mdg_user:TuClaveSegura123!@127.0.0.1:3306/mdg_cibersegura?charset=utf8mb4

# Desactivado para crear las tablas limpiamente mediante migraciones (Flask-Migrate/Alembic)
AUTO_CREATE_TABLES=false
AUTO_SEED_DATA=false
```

> **Si tu contraseña tiene caracteres especiales** como `@`, `#`, `%`, `/` o `:`, evita usarlos en la contraseña de `mdg_user` o codifícalos en formato URL (por ejemplo `@` → `%40`).

### Paso 5: Crear las tablas en MySQL y sembrar los datos iniciales
Con el entorno `.venv` activado y estando en la raíz del proyecto:

```bash
# 1. Aplicar todas las migraciones de Alembic sobre MySQL (crea las 12 tablas + alembic_version)
flask --app app db upgrade

# 2. Insertar roles, 8 temas, lecciones, actividades/simulaciones, evaluaciones y usuarios semilla
flask --app app seed
```

Deberías ver al final: `¡Datos semilla sembrados con éxito!`.

> **Alternativa rápida (sin Alembic):** si prefieres no usar `flask db upgrade`, puedes dejar `AUTO_CREATE_TABLES=true` y `AUTO_SEED_DATA=true` en `.env` y saltar directamente al Paso 6; al arrancar `app.py`, SQLAlchemy creará las 12 tablas y sembrará los datos automáticamente. Si luego quieres usar Alembic, ejecuta una sola vez `flask --app app db stamp head`.

### Paso 6: Ejecutar la aplicación por primera vez
Inicia el servidor de desarrollo de Flask:

```bash
python app.py
```

Verás una salida indicando que Flask está escuchando en `http://127.0.0.1:5000`.
Abre en tu navegador:
- **Plataforma web**: `http://127.0.0.1:5000`
- **Verificación de API**: `http://127.0.0.1:5000/api/v1/salud`

---

## 4. Credenciales iniciales de prueba (semillas)

El comando `flask --app app seed` (o `AUTO_SEED_DATA=true`) crea estas cuentas definidas en [`app/seeds.py`](../app/seeds.py):

| Rol | Correo | Contraseña |
| :--- | :--- | :--- |
| **Administrador** | `admin@guadalupe.gob.pe` | `Admin1234!` |
| **Ciudadano** | `ciudadano@ejemplo.com` | `Ciudadano123!` |

> **Nota sobre recuperación de contraseña:** la ruta `/recuperar-password` genera un token temporal y escribe el enlace de recuperación en la consola/logs del servidor Flask (no envía correos SMTP externos).

---

## 5. Cómo conectarte desde MySQL Workbench

Una vez ejecutado el Paso 3 (usuario y base de datos) y el Paso 5 (tablas creadas), abre **MySQL Workbench** y crea una nueva conexión (`+` junto a *MySQL Connections*) con estos datos:

- **Connection Name**: `MDG Cibersegura Local`
- **Connection Method**: `Standard (TCP/IP)`
- **Hostname**: `127.0.0.1`
- **Port**: `3306`
- **Username**: `mdg_user`
- **Password**: pulsa *Store in Vault...* e ingresa `TuClaveSegura123!`
- **Default Schema**: `mdg_cibersegura`

Haz clic en **Test Connection** y luego en **OK**.

Al abrir la conexión podrás ejecutar consultas de verificación en MySQL Workbench:

```sql
USE mdg_cibersegura;
SHOW TABLES;
SELECT id_tema, orden, titulo, estado FROM tema ORDER BY orden;
SELECT u.id_usuario, u.nombres, u.correo, r.nombre AS rol
FROM usuario u
JOIN rol r ON r.id_rol = u.id_rol;
```

---

## 6. Ejecutar las pruebas automatizadas (`pytest`)

Para comprobar que todo el sistema pasa sus pruebas (con `.venv` activado):

```bash
pytest
```

Las pruebas usan una base de datos SQLite en memoria (`sqlite:///:memory:` definida en [`tests/conftest.py`](../tests/conftest.py)), por lo que **no borran ni modifican** los datos de tu base de datos MySQL.

---

## 7. Solución rápida de problemas frecuentes

- **`ensurepip is not available` al crear `.venv`**: falta instalar `sudo apt install -y python3.12-venv`.
- **`RuntimeError: 'cryptography' package is required for sha256_password or caching_sha2_password`**: falta instalar `pip install cryptography` dentro del `.venv`.
- **`Access denied for user 'root'@'localhost'` desde Flask o Workbench**: en Ubuntu `root` usa `auth_socket`; usa el usuario `mdg_user` creado en el Paso 3.
- **`Table 'rol' already exists` al ejecutar `flask --app app db upgrade`**: dejaste `AUTO_CREATE_TABLES=true` en `.env`. Cambia a `AUTO_CREATE_TABLES=false` (y `AUTO_SEED_DATA=false`), borra/recrea el esquema vacío `mdg_cibersegura` y vuelve a correr `flask --app app db upgrade` y `flask --app app seed`.
- **`Can't connect to MySQL server on '127.0.0.1'`**: el servicio MySQL no está iniciado; ejecuta `sudo systemctl start mysql`.

