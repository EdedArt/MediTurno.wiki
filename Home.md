# Especificación de Requisitos de Software (SRS)

**Versión**: 1.0  
**Preparado por**: *Edgar Mauricio Arteaga Realpe*  
**Organización**: *Centro Médico Virtual*  
**Fecha de creación**: 28 de abril de 2025

---

# 1. Introducción

## 1.1 Propósito
Este documento describe los requisitos del sistema de agendamiento y gestión de citas médicas para un centro médico virtual.

## 1.2 Convenciones del Documento
- **RF**: Requisitos Funcionales
- **RNF**: Requisitos No Funcionales

## 1.3 Audiencia Objetivo y Sugerencias de Lectura
Dirigido a desarrolladores, gerentes de proyecto, usuarios finales y QA. Se recomienda iniciar con las secciones 2 y 4.

## 1.4 Alcance del Producto
Facilitar la gestión integral de citas médicas, mejorando la eficiencia del servicio médico.

## 1.5 Referencias
- Casos de Uso 
[Casos de Uso.docx](https://github.com/user-attachments/files/19946085/Casos.de.Uso.docx)

- Historias de Usuario
[Historias de Usuario.docx](https://github.com/user-attachments/files/19946094/Historias.de.Usuario.docx)

- Requisitos Funcionales y No Funcionales
[Requisitos Funcionales (No).docx](https://github.com/user-attachments/files/19946102/Requisitos.Funcionales.No.docx)

- Plantilla SRS IEEE
[Plantilla_SRS_Espanol_Completa.pdf](https://github.com/user-attachments/files/19946107/Plantilla_SRS_Espanol_Completa.pdf)

---

# 2. Descripción General
##  2.1 Perspectiva del Producto
Esta sección presenta la perspectiva general del producto desde el punto de vista del usuario y el entorno donde se implementará. El sistema de gestión de citas médicas es una aplicación web y móvil que centraliza la interacción entre pacientes, médicos y administradores, mediante una interfaz amigable y segura.

El sistema será accedido por distintos tipos de usuarios a través de:

- **Navegadores web modernos (Chrome, Firefox, Edge, Opera)**.

- **Aplicaciones móviles (Android/iOS)**.

Diagrama de Contexto
En el siguiente diagrama de contexto se ilustran los actores externos (usuarios del sistema) y cómo se relacionan con el sistema central. Este modelo permite entender de manera visual el flujo general de información entre los distintos componentes externos y el sistema.
![image](https://github.com/user-attachments/assets/0eefaab3-ee13-4da5-b20e-174842f2c100)
##  2.2 Product Functions
Esta sección describe las funciones clave del sistema desde un enfoque técnico. Se representa mediante un diagrama de clases UML, que permite visualizar cómo se organizan los diferentes componentes del sistema, qué funciones realiza cada uno y cómo interactúan entre sí.

El diagrama incluye clases como:

- **Paciente**: Puede registrarse, agendar, modificar y cancelar citas.

- **Médico**: Consulta pacientes y gestiona urgencias.

- **Administrador**: Gestiona usuarios, roles y genera reportes.

- **Horario Médico**: Registra la disponibilidad del médico.

- **Notificación**: Se genera y se envía al usuario final.

Las relaciones entre estas clases están organizadas en torno a responsabilidades claras: gestionar, consultar, enviar, etc., facilitando así el diseño orientado a objetos y la implementación del backend.

Diagrama de Clases
El siguiente diagrama de clases UML representa las funciones internas del sistema, mostrando métodos clave y asociaciones entre entidades.
![image](https://github.com/user-attachments/assets/02c1cfac-0e79-4673-8ad8-efa51fc3c876)

##  2.3 Clases de Usuarios y Características

| Rol | Descripción |
|:---|:---|
| Paciente | Gestiona citas, historial y perfil |
| Médico | Administra disponibilidad |
| Administrador | Gestiona usuarios, reportes |

## 2.4 Entorno Operativo

**Cliente (usuario final):**
- Navegadores compatibles:
  - Google Chrome versión 90 o superior
  - Microsoft Edge versión 90 o superior
  - Mozilla Firefox versión 88 o superior
  - Opera versión 75 o superior
- Dispositivo: PC, laptop o smartphone con conexión a internet.
- Sistema operativo:
  - Windows 10 o superior
  - macOS Catalina o superior
  - Android 10 o superior
  - iOS 14 o superior
- Requerimientos de hardware recomendados:
  - Memoria RAM: mínimo 4 GB
  - Almacenamiento: SSD recomendado (mínimo 500 MB libres para caché y archivos temporales)
  - Procesador: mínimo Dual-Core (2 núcleos)

**Servidor (backend):**
- Sistema operativo: Linux (Ubuntu Server 20.04 LTS recomendado).
- Servidor web: Apache 2.4 o Nginx 1.18.
- Base de datos: MySQL 8.0 o superior.
- Lenguajes: PHP 8.0 o Node.js 16.x.
- Requerimientos de hardware recomendados:
  - Memoria RAM: mínimo 8 GB
  - Almacenamiento: SSD mínimo de 100 GB
  - Procesador: Quad-Core (4 núcleos)

**Notas adicionales:**
- Todas las comunicaciones deben realizarse bajo el protocolo HTTPS para garantizar la seguridad de los datos.
- Se recomienda navegador actualizado para evitar vulnerabilidades de seguridad.


## 2.5 Restricciones de Diseño e Implementación
- Cumplimiento de Ley de Datos Personales
- Autenticación segura
- Lenguaje Python
- Frame work Django

## 2.6 Documentación para el Usuario
- Manual Web y Móvil
- Ayuda en línea
- Guía de Uso
- Video explicando

## 2.7 Supuestos y Dependencias

- Se asume que los usuarios (pacientes, médicos y administradores) disponen de un dispositivo compatible (PC, laptop o smartphone) y acceso a Internet.
- Se asume que los navegadores utilizados están actualizados a las versiones mínimas requeridas (Chrome 90+, Edge 90+, Firefox 88+, Opera 75+).
- El proveedor de servicios de SMS y correo electrónico (notificaciones) estará activo y funcional 24/7.
- Los usuarios manejarán sus credenciales de acceso de forma segura y no compartirán contraseñas.
- El sistema contará con copias de seguridad automáticas para proteger los datos almacenados en la base de datos.
- Se asumirá una carga inicial de hasta 500 usuarios concurrentes, con posibilidades de escalabilidad en el futuro.
- La infraestructura del servidor tendrá configuraciones de alta disponibilidad y tolerancia a fallos básicos (RAID en discos, redundancia de red).
- El sistema backend utilizará servicios de base de datos relacional (MySQL 8.0 o superior) y no relacional opcionalmente en futuras versiones.
- Todas las comunicaciones serán cifradas mediante protocolo HTTPS, cumpliendo con políticas de seguridad de datos personales.
- La interfaz de usuario seguirá principios de diseño responsivo para su correcta visualización en distintos tamaños de pantalla.
- Se dependerá del cumplimiento normativo local sobre tratamiento de datos personales (por ejemplo, GDPR o equivalente nacional).
- Se espera que el servidor de producción esté configurado con actualizaciones automáticas de seguridad.


---

# 3. Requisitos de Interfaz Externa

## 3.1 Interfaces de Usuario

El sistema contará con una interfaz gráfica de usuario (GUI) intuitiva, responsiva y moderna, diseñada para facilitar la experiencia del usuario en cualquier dispositivo.

![ST](https://github.com/user-attachments/assets/8cf462ab-472e-4d17-a668-8b374db4f7ba)


## 3.2 Interfaces de Hardware
- Dispositivos móviles
- PCs de escritorio (Pantalla, teclado, mouse)

## 3.3 Interfaces de Software
- Base de datos SQL
- APIs REST

## 3.4 Interfaces de Comunicación
- HTTPS para comunicaciones seguras

---
# 4. Características del Sistema

## 4.1 Historias de Usuario Clave
### 4.1.1 Módulo de Gestión de Usuarios
Objetivo: Registro, inicio de sesión, y administración de cuentas de usuario (pacientes, médicos, administradores).

| Código | Título |
|--------|--------|
| [HU_001](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/1) | Registro de Usuarios |
| [HU_002](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/2) | Inicio de Sesión |
| [HU_013](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/13) | Roles de Usuario |

### 4.1.2 Módulo de Agendamiento de Citas
Objetivo: Gestión completa del ciclo de vida de una cita médica.
| Código | Título |
|--------|--------|
| [HU_003](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/3) | Agendamiento de Citas |
| [HU_004](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/4) | Modificación de Citas |
| [HU_005](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/5) | Cancelación de Citas |
| [HU_010](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/10) | Confirmación de Citas |

### 4.1.3 Módulo de Horarios y Disponibilidad Médica
Objetivo: Gestión del tiempo del médico para asegurar disponibilidad precisa.
| Código | Título |
|--------|--------|
| [HU_006](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/6) | Gestión de Horarios de Médicos |

### 4.1.4 Módulo de Comunicación y Notificaciones
Objetivo: Informar a los pacientes sobre su atención médica mediante recordatorios y confirmaciones.
| Código | Título |
|--------|--------|
| [HU_007](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/7) | Notificaciones y Recordatorios|
| [HU_010](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/10) | Confirmación de Citas(relevante también aquí) |

### 4.1.5 Módulo de Búsqueda y Selección de Médicos
Objetivo: Permitir a los pacientes encontrar médicos que se ajusten a sus necesidades.
| Código | Título |
|--------|--------|
| [HU_008](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/8) | Búsqueda de Médicos |

### 4.1.6 Módulo de Historial del Paciente
Objetivo: Proveer acceso al historial de citas para seguimiento y documentación personal. 
| Código | Título |
|--------|--------|
| [HU_009](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/9) | Historial de Citas |

### 4.1.7 Módulo de Atención en Urgencias
Objetivo: Manejo rápido y prioritario de casos urgentes.
| Código | Título |
|--------|--------|
| [HU_012](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/12) | Gestión de Urgencias |

### 4.1.8 Módulo de Infraestructura y Consultorios
Objetivo: Informar a los pacientes sobre ubicación física para atención.
| Código | Título |
|--------|--------|
| [HU_011](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/11) | Asignación de Consultorios |

### 4.1.9 Módulo de Soporte y Ayuda
Objetivo: Atender dudas y problemas técnicos o funcionales de los usuarios.
| Código | Título |
|--------|--------|
| [HU_014](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/14) | Soporte y Ayuda |

### 4.1.10 Módulo de Reportes y Control Administrativo
Objetivo: Ayudar al personal administrativo a gestionar la calidad del servicio.
| Código | Título |
|--------|--------|
| [HU_015](https://github.com/migueltovarb/ISWREQUERIMIENTOS_10184-1/issues/15) | Reporte de Inasistencias |


## 4.2 Requisitos Funcionales 

| Código | Descripción                                                                 |
|--------|-----------------------------------------------------------------------------|
| RF-001  |El sistema debe permitir a los pacientes registrarse con datos personales y de contacto.| 
| RF-002 | Los usuarios deben poder autenticarse con correo y contraseña.                                 | 
| RF-003  | El sistema debe permitir a los pacientes programar citas con médicos según su disponibilidad.                    | 
| RF-004  | Los pacientes deben poder reprogramar sus citas si hay disponibilidad                             | 
| RF-005 | Los pacientes deben poder cancelar citas previamente agendadas.                                 | 
| RF-006  | Los médicos deben poder definir y actualizar su disponibilidad de horarios.                   | 
| RF-007  | El sistema debe enviar recordatorios automáticos de citas por correo electrónico y/o mensaje de texto.                                    | 
| RF-008 | Los pacientes deben poder buscar médicos por especialidad y disponibilidad.                   | 
| RF-009  | Los pacientes deben poder consultar su historial de citas pasadas y futuras.                         | 
| RF-010  | Los pacientes deben recibir una confirmación de cita al agendar, modificar o cancelar.                                 | 
| RF-011  | El sistema debe indicar en qué consultorio será atendido el paciente.                         | 
| RF-012  | Debe existir una opción para asignar citas prioritarias en casos urgentes.                                  | 
| RF-013  | El sistema debe diferenciar entre pacientes, médicos y administradores con permisos específicos.                    | 
| RF-014  | Debe contar con una sección de preguntas frecuentes y contacto con soporte técnico.                             | 
| RF-015  | El sistema debe registrar cuando un paciente no asiste a su cita.                                  | 

---

# 5. Nonfunctional Requirements

## 5.1	Requisitos No Funcionales
### 5.1.1. Mantenibilidad:
*RNF_001:* El sistema debe poder manejar un número creciente de usuarios sin afectar el rendimiento.

| ID: EC001 | Mantenibilidad | Versión | 0.1 |
|-----------|----------------|---------|-----|
| *Fuente* | *Estímulo* | *Artefacto* | *Ambiente* |
| Administrador del Sistema | Se solicita actualización del sistema | Soporte y Ayuda | En Operación normal |

| Respuesta | Medida de la Respuesta |
|-----------|------------------------|
| Se aplican actualizaciones sin interrumpir el servicio | Interrupción menor a 1 minuto |

### 5.1.2. Usabilidad:
*RNF_002:* El sistema debe contar con una interfaz intuitiva y fácil de usar tanto en web como en móvil.

| ID: EC003 | Usabilidad | Versión | 0.1 |
|-----------|----------------|---------|-----|
| *Fuente* | *Estímulo* | *Artefacto* | *Ambiente* |
| Cliente | Intenta realizar una reserva | Interfaz de usuario | Navegador web o app móvil |

| Respuesta | Medida de la Respuesta |
|-----------|------------------------|
| El usuario agendo su cita correctamente | Máximo 3 pasos para completar una cita |

### 5.1.3. Rendimiento:
*RNF_004:* El sistema debe responder a las solicitudes de búsqueda de disponibilidad de habitaciones en menos de 2 segundos bajo carga normal.

| ID: EC004 | Rendimiento | Versión | 0.1 |
|-----------|----------------|---------|-----|
| *Fuente* | *Estímulo* | *Artefacto* | *Ambiente* |
| Paciente o Doctor | Solicita disponibilidad de citas | Citas medicas | Operación normal |

| Respuesta | Medida de la Respuesta |
|-----------|------------------------|
| Se muestra disponibilidad rápidamente | Menos de 2 segundos por consulta |

### 5.1.4. Disponibilidad:
*RNF005:* El sistema debe estar disponible el 99.9% del tiempo, excluyendo el tiempo programado para mantenimiento.

| ID: EC005 | Disponibilidad | Versión | 0.1 |
|-----------|----------------|---------|-----|
| *Fuente* | *Estímulo* | *Artefacto* | *Ambiente* |
| Cliente | Accede al sistema | Citas medicas | Cualquier momento del mes |

| Respuesta | Medida de la Respuesta |
|-----------|------------------------|
| El sistema responde correctamente | 99.9% de disponibilidad |

## 5.2. Objetivos de Negocio:
| Descripción del Objetivo | Tiempo de Cumplimiento | Mejora Esperada al Negocio |
|--------------------------|------------------------|----------------------------|
| Facilitar el agendamiento de citas el hospitales para facilitar la eficiencia médica | 1 año, anualmente | Eficiencia en el ámbito hospitalario |

| Descripción del Objetivo | Tiempo de Cumplimiento | Mejora Esperada al Negocio |
|--------------------------|------------------------|----------------------------|
| Agendamiento de citar ordenado y rápido | 1 año, anualmente | Incremento en ingresos captados |

## 5.3. Restricciones de Negocio:
| Descripción de la Restricción | Usuario que expresa esta Restricción | Justificación Para esta Restricción |
|--------------------------|------------------------|----------------------------|
| El sistema debe entrar en operación en menos de un año | Junta directiva internacional | Se podría perder el 30% de los clientes de no hacerlo antes de un año |

## 5.4. Restricciones de Tecnología:
| Descripción de la Restricción | Usuario que expresa la Restricción | Justificación Para esta Restricción |
|--------------------------|------------------------|----------------------------|
| Equipo de arquitectura solo puede estar por 4 meses contratado | Junta directiva internacional | No se cuenta con más presupuesto para meses adicionales |

| Descripción de la Restricción | Usuario que expresa la Restricción | Justificación Para esta Restricción |
|--------------------------|------------------------|----------------------------|
| El lenguaje de programación que debe utilizarse es Python | Gerencia de tecnología | Es el lenguaje en el que tiene experiencia el equipo de trabajo |

## 5.5 Reglas del Negocio

![image](https://github.com/user-attachments/assets/36409782-4e0b-4ca6-aaa9-0f8f0b6bdada)




