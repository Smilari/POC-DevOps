# POC de Integración: HL7 v2 a FHIR

Este proyecto implementa una Prueba de Concepto (POC) para la interoperabilidad de mensajes sanitarios. El sistema orquesta la recepción de mensajes HL7 v2.x, su persistencia en formato crudo para auditoría y su transformación a recursos FHIR.

## 🛠 Stack Tecnológico

* **Mirth Connect:** Motor de integración y transformación.
* **PostgreSQL:** Base de datos relacional para persistencia.
* **HAPI FHIR JPA Server:** Servidor estándar HL7 FHIR.
* **Docker & Docker Compose:** Contenerización y orquestación.

## 📋 Requisitos Previos

* Docker Desktop instalado y corriendo.
* Git.
* Un cliente SQL.

## 🚀 Guía de Despliegue

### 1. Clonar el repositorio

    git clone <URL_DEL_REPO>
    cd <NOMBRE_CARPETA>

### 2. Iniciar la infraestructura
Levantamos los servicios (Base de Datos, Mirth Connect y FHIR Server) en una red aislada:

    docker-compose up -d


### 3. Configuración de Base de Datos
Conectarse mediante un cliente SQL con las siguientes credenciales:
* **Host:** `localhost`
* **Puerto:** `5432`
* **Base de datos:** `hl7db`
* **Usuario:** `user`
* **Contraseña:** `password`

**Inicialización:** Ejecutar el script SQL ubicado en `sql/init.sql`

### 4. Configuración de Mirth Connect
1.  Acceder al panel de administración: [https://localhost:8443](https://localhost:8443) o [http://localhost:8080](http://localhost:8080).
2.  Credenciales por defecto: **Usuario:** `admin` / **Contraseña:** `admin`.
3.  Ir a la sección **Channels** en el menú izquierdo.
4.  Hacer clic derecho -> **Import Channel**.
5.  Seleccionar el archivo `mirth/HL7_Processor.xml` incluido en este repositorio.
6.  Hacer clic en **Deploy Channel** para iniciar el servicio.

---

## 🧪 Demostración

Seguir los siguientes pasos para validar el funcionamiento de la integración:

### Paso 1: Enviar mensaje HL7
Enviar el siguiente mensaje HL7 al puerto **TCP 6661** (usando Mirth Connect):

    MSH|^~\&|HIS|RIH|EKG|EKG|200202150930||ADT^A01|MSG00001|P|2.3
    PID|1||123456||PEREZ^JUAN

### Paso 2: Verificar Persistencia
Consultar la base de datos para verificar que el mensaje crudo se guardó correctamente:

    SELECT * FROM hl7_raw_messages ORDER BY id DESC;

### Paso 3: Verificar Transformación
El sistema transforma el mensaje HL7 a formato JSON FHIR y agrega un prefijo alfanumérico (`PAT-`) al ID para cumplir con las validaciones del servidor HAPI.

Verificar el recurso Patient creado accediendo al siguiente Endpoint:

* **URL:** [http://localhost:8081/fhir/Patient/PAT-123456](http://localhost:8081/fhir/Patient/PAT-123456)
* **Resultado esperado:** Un JSON con el recurso `Patient`, conteniendo el nombre "JUAN PEREZ".

---

## ⚙️ Estructura del Proyecto

    .
    ├── docker-compose.yml      # Orquestación de servicios
    ├── README.md               # Documentación
    ├── sql/
    │   └── init.sql            # Script de creación de tabla
    └── mirth/
        └── HL7_Processor.xml   # Lógica del canal exportada