# TP5 - Diseño de Sistemas de Software

## 📘 Descripción del Proyecto
Este trabajo práctico aborda el desarrollo de un **sistema de registro de estudiantes** basado en una **arquitectura de microservicios**, implementada con **Spring Boot**.  
El sistema gestiona información académica y administrativa de los estudiantes, incluyendo sus datos personales, las carreras en las que están inscriptos y su progreso académico.

El proyecto fue realizado en el marco de la materia **Diseño de Sistemas de Software** (UNICEN - Facultad de Ciencias Exactas).

---

## 👥 Integrantes
- **Díaz Graziano, Adán Matías**  
- **Boroni, Esteban**  
- **Ciganda Azcárate, Gregorio Tomás**  
- **Pino, Conrado**

**Docente a cargo:** María Carolina Díaz  
**Fecha:** 13/11/2024

---

## 🧩 Arquitectura del Sistema

El sistema se compone de **tres microservicios principales**, los cuales interactúan entre sí a través de endpoints REST y se registran en un servidor de descubrimiento:

### 1. Microservicio de Gestión de Estudiantes
Responsable de:
- Registrar nuevos estudiantes.  
- Gestionar su matrícula en distintas carreras.  
- Consultar estudiantes por libreta, género o ciudad.  
- Realizar operaciones CRUD sobre la entidad *Alumno*.  

Incluye las tablas:
- `alumno`  
- `alumno_carrera`

### 2. Microservicio de Gestión de Facultad
Encargado de:
- Administrar la información de las carreras.  
- Listar carreras y sus alumnos inscriptos.  
- Consultar carreras por nombre o cantidad de inscriptos.  

Incluye la tabla:
- `carrera`

### 3. Microservicio de Descubrimiento de Servicios
Implementado con **Netflix Eureka**, permite que los microservicios de Estudiantes y Facultad:
- Se registren y descubran dinámicamente.
- Se comuniquen sin depender de configuraciones estáticas.
- Escalen de forma dinámica según la demanda.

---

## ⚙️ Tecnologías Utilizadas
- **Java 17+**  
- **Spring Boot**  
- **Spring Cloud Netflix Eureka**  
- **Maven**  
- **REST API**  
- **Postman (testing de endpoints)**  
- **MySQL / H2 Database**

---

## 🚀 Ejecución del Proyecto

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/<usuario>/<repositorio>.git
   cd <repositorio>
   ```

2. **Ejecutar los servicios:**
   - Iniciar primero el servidor de descubrimiento (`eureka-server`).
   - Luego iniciar los microservicios de `estudiantes` y `facultad`.

3. **Probar los endpoints:**
   - Los endpoints pueden probarse desde **Postman** o **curl**.
   - Ejemplo:
     ```
     GET http://localhost:8081/alumnos
     GET http://localhost:8082/carreras
     ```

---

## 🧠 Reflexión y Conclusiones

El uso de microservicios en este proyecto permitió comprender los beneficios de la **escalabilidad**, el **aislamiento** y la **tolerancia a fallos**.  
Sin embargo, también se observó que para sistemas pequeños, la complejidad adicional —debido a la comunicación entre servicios y la gestión de infraestructura— puede resultar innecesaria.  

En este caso, una **arquitectura monolítica** podría ser más adecuada, ofreciendo una solución más simple y fácil de mantener.

---

## 📄 Informe Completo
El informe detallado del trabajo se encuentra en el archivo:  
📘 **[TP5-Informe.pdf](./TP5-Informe.pdf)**

---

## 🏫 Materia
**Diseño de Sistemas de Software**  
Facultad de Ciencias Exactas — UNICEN  
Año: **2024**
# Microservicios
