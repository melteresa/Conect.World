# Conect.World - Especificación de Requerimientos de Software (SRS)

## 1. Encabezado e Identidad

* **Nombre del Proyecto:** Conect.World
* **Logo:** ![Logo Conect.World](logo_aplicacion.png)
* **Integrantes:**
  * Paula Núñez
* **Fecha:** 14 de octubre de 2026

---

## 2. Introducción y Alcance

### Descripción General del Problema
El aprendizaje de idiomas mediante plataformas digitales suele presentar limitaciones relacionadas con la práctica conversacional auténtica, la retroalimentación inmediata sobre errores gramaticales, el seguimiento de la pronunciación y la personalización del proceso de estudio. Muchas herramientas ofrecen ejercicios estáticos o métodos de enseñanza poco adaptativos que no consideran las necesidades específicas de cada estudiante.

Conect.World busca resolver estas limitaciones mediante una plataforma web inteligente que combine tecnologías de Inteligencia Artificial, reconocimiento de voz y repetición espaciada para ofrecer una experiencia de aprendizaje personalizada, interactiva y accesible.

### Objetivo del Sistema
Conect.World tiene como objetivo proporcionar una plataforma web innovadora para el aprendizaje de idiomas que permita a los usuarios desarrollar sus habilidades lingüísticas mediante la interacción continua con un tutor conversacional basado en Inteligencia Artificial. El sistema busca crear una experiencia educativa personalizada donde cada usuario pueda practicar escritura, conversación y pronunciación en entornos realistas y dinámicos.

La plataforma analizará automáticamente el desempeño del estudiante identificando errores gramaticales, deficiencias de vocabulario y problemas de pronunciación. A partir de esta información, generará contenido de refuerzo personalizado en forma de flashcards inteligentes gestionadas mediante un algoritmo de repetición espaciada (SRS), optimizando la retención de conocimiento a largo plazo.

Además, el sistema incorporará mecanismos de gamificación como puntos de experiencia, niveles, logros y rachas de estudio para incrementar la motivación y el compromiso de los usuarios. Todo el progreso será almacenado y visualizado mediante dashboards interactivos con gráficos estadísticos que permitan evaluar la evolución del aprendizaje.

Conect.World estará diseñado para ser accesible, intuitivo y adaptable a usuarios de distintas edades y niveles de experiencia tecnológica, cumpliendo con los estándares de accesibilidad WCAG 2.1 AA. El producto inicial se enfocará en el aprendizaje de inglés e italiano, proporcionando una base sólida para futuras ampliaciones hacia otros idiomas.

### Alcance

**Incluye:**
* Aprendizaje de inglés e italiano.
* Tutor conversacional basado en IA.
* Corrección gramatical y léxica.
* Reconocimiento y evaluación de voz.
* Generación automática de flashcards.
* Sistema de repetición espaciada.
* Gamificación.
* Panel de progreso y analítica.
* Gestión de usuarios mediante autenticación JWT.

**Alcance Negativo (Lo que el proyecto NO hará):**
* Enseñanza mediante videollamadas con profesores humanos.
* Mercado de cursos externos.
* Procesamiento de pagos o suscripciones.
* Aplicación móvil nativa en la primera versión.
* Certificaciones oficiales de idiomas.
* Integración con redes sociales.
* Traducción automática de documentos completos.
* Soporte para idiomas distintos a inglés e italiano en el MVP.

### Usuarios y Roles
* **Estudiante:** Registrarse e iniciar sesión, practicar conversaciones, realizar ejercicios de pronunciación, gestionar flashcards y consultar estadísticas y progreso.
* **Administrador:** Gestionar usuarios, supervisar métricas generales, configurar logros y parámetros globales, y administrar contenido del sistema.

### Servicios Externos
* Motor de Inteligencia Artificial (API de LLM).
* Servicio de reconocimiento de voz (Web Speech API / Whisper).

### Objetivo General
Desarrollar una aplicación web inteligente que facilite el aprendizaje de idiomas mediante tutorías conversacionales impulsadas por Inteligencia Artificial, análisis de pronunciación, repetición espaciada y gamificación.

### Objetivos Específicos
* Implementar un tutor conversacional basado en IA.
* Permitir la práctica oral mediante reconocimiento de voz.
* Detectar y corregir errores gramaticales y de vocabulario.
* Generar flashcards de forma automática.
* Aplicar algoritmos SRS para optimizar el aprendizaje.
* Motivar a los usuarios mediante elementos de gamificación.
* Visualizar métricas de progreso mediante dashboards interactivos.
* Garantizar accesibilidad conforme a WCAG 2.1 AA.

---

## 3. Requerimientos Funcionales (RF)

| ID | Requerimiento | Descripción |
| :--- | :--- | :--- |
| **RF-01** | Registro de Usuario | El sistema deberá permitir el registro mediante correo electrónico y contraseña. |
| **RF-02** | Inicio de Sesión | El sistema deberá autenticar usuarios utilizando JWT. |
| **RF-03** | Recuperación de Contraseña | El sistema deberá permitir el restablecimiento de contraseña mediante correo electrónico. |
| **RF-04** | Gestión de Perfil | El usuario podrá modificar sus datos personales y preferencias de aprendizaje. |
| **RF-05** | Selección de Idioma | El usuario podrá elegir entre inglés e italiano. |
| **RF-06** | Tutor Conversacional IA | El sistema deberá permitir conversaciones en lenguaje natural con un tutor basado en IA. |
| **RF-07** | Corrección Gramatical | El tutor deberá identificar errores gramaticales y proporcionar sugerencias de mejora. |
| **RF-08** | Corrección de Vocabulario | El sistema deberá detectar uso incorrecto de palabras y proponer alternativas. |
| **RF-09** | Historial de Conversaciones | El usuario podrá consultar conversaciones anteriores. |
| **RF-10** | Entrada por Voz | El sistema deberá admitir mensajes de voz para interactuar con el tutor. |
| **RF-11** | Reconocimiento de Voz | El sistema deberá transcribir automáticamente la entrada de audio. |
| **RF-12** | Evaluación de Pronunciación | El sistema deberá asignar una puntuación de pronunciación. |
| **RF-13** | Retroalimentación de Pronunciación | El sistema deberá mostrar recomendaciones para mejorar la pronunciación. |
| **RF-14** | Generación Automática de Flashcards | El sistema deberá generar flashcards a partir de errores detectados. |
| **RF-15** | Gestión de Flashcards | El usuario podrá crear, editar y eliminar flashcards. |
| **RF-16** | Repetición Espaciada | El sistema deberá programar repasos utilizando algoritmos SRS. |
| **RF-17** | Registro de Progreso | El sistema deberá registrar el desempeño del usuario. |
| **RF-18** | Sistema de Puntos | El usuario obtendrá puntos al completar actividades. |
| **RF-19** | Sistema de Logros | El sistema deberá otorgar insignias por hitos alcanzados. |
| **RF-20** | Rachas Diarias | El sistema deberá registrar días consecutivos de actividad. |
| **RF-21** | Dashboard de Progreso | El usuario podrá consultar estadísticas mediante gráficos interactivos. |
| **RF-22** | Panel Administrativo | El administrador podrá gestionar usuarios y configuraciones globales. |
| **RF-23** | Búsqueda Semántica | El sistema deberá utilizar `pgvector` para mejorar consultas relacionadas con aprendizaje y vocabulario. |
| **RF-24** | Registro de Actividad | El sistema deberá almacenar eventos relevantes para auditoría y análisis. |

---

## 4. Requerimientos No Funcionales (RNF)

* **RNF-01 Rendimiento:** El tiempo promedio de respuesta de la aplicación no deberá superar los 3 segundos para operaciones comunes.
* **RNF-02 Disponibilidad:** El sistema deberá estar disponible al menos el 99% del tiempo.
* **RNF-03 Seguridad:** Las contraseñas deberán almacenarse utilizando algoritmos de hash seguros (`bcrypt`).
* **RNF-04 Autenticación:** Las sesiones deberán gestionarse mediante tokens JWT.
* **RNF-05 Protección de Datos:** Toda la comunicación deberá utilizar protocolo HTTPS.
* **RNF-06 Escalabilidad:** La arquitectura deberá permitir la incorporación futura de nuevos idiomas.
* **RNF-07 Compatibilidad:** La aplicación deberá funcionar correctamente en Chrome, Firefox, Edge y Safari.
* **RNF-08 Usabilidad:** La interfaz deberá ser intuitiva y requerir un mínimo proceso de aprendizaje.
* **RNF-09 Accesibilidad:** La aplicación deberá cumplir los requisitos WCAG 2.1 AA.
* **RNF-10 Diseño Responsive:** La interfaz deberá adaptarse a computadoras, tablets y dispositivos móviles.
* **RNF-11 Mantenibilidad:** La arquitectura deberá seguir principios modulares para facilitar futuras ampliaciones.
* **RNF-12 Integridad de Datos:** El sistema deberá garantizar consistencia y recuperación ante errores.

---

## 5. Casos de Uso

### CU-01 Registrarse
* **Actor:** Estudiante
* **Precondición:** No poseer cuenta registrada.
* **Flujo Principal:**
  1. El usuario accede al formulario.
  2. Ingresa correo y contraseña.
  3. El sistema valida la información.
  4. Se crea la cuenta.
* **Resultado:** Usuario registrado correctamente.
* **Requisitos Relacionados:** RF-01

### CU-02 Iniciar Sesión
* **Actor:** Estudiante
* **Precondición:** Cuenta registrada.
* **Flujo Principal:**
  1. Ingresa credenciales.
  2. El sistema valida información.
  3. Se genera JWT.
  4. Se concede acceso.
* **Resultado:** Sesión iniciada.
* **Requisitos Relacionados:** RF-02

### CU-03 Conversar con el Tutor IA
* **Actor:** Estudiante
* **Precondición:** Usuario autenticado.
* **Flujo Principal:**
  1. Selecciona idioma.
  2. Envía mensaje o audio.
  3. La IA procesa la solicitud.
  4. El sistema responde.
  5. Se registran correcciones.
* **Resultado:** Práctica conversacional completada.
* **Requisitos Relacionados:** RF-06, RF-07, RF-08, RF-10

### CU-04 Practicar Pronunciación
* **Actor:** Estudiante
* **Precondición:** Micrófono disponible.
* **Flujo Principal:**
  1. El usuario graba audio.
  2. El sistema lo transcribe.
  3. Evalúa pronunciación.
  4. Muestra puntuación y recomendaciones.
* **Resultado:** Retroalimentación inmediata.
* **Requisitos Relacionados:** RF-11, RF-12, RF-13

### CU-05 Revisar Flashcards
* **Actor:** Estudiante
* **Precondición:** Existencia de tarjetas de estudio.
* **Flujo Principal:**
  1. El usuario accede al módulo.
  2. El sistema muestra tarjetas pendientes.
  3. El usuario responde.
  4. El sistema reprograma el siguiente repaso.
* **Resultado:** Actualización del plan de revisión.
* **Requisitos Relacionados:** RF-14, RF-15, RF-16

### CU-06 Consultar Dashboard
* **Actor:** Estudiante
* **Precondición:** Existencia de actividad registrada.
* **Flujo Principal:**
  1. Accede al dashboard.
  2. Consulta estadísticas.
  3. Analiza evolución.
* **Resultado:** Visualización del progreso personal.
* **Requisitos Relacionados:** RF-17, RF-18, RF-19, RF-20, RF-21

---

## 6. Stack Tecnológico Sugerido

* **Frontend:** Svelte 5, SvelteKit, TypeScript, TailwindCSS, Chart.js / Apache ECharts.
* **Backend:** Python, FastAPI, Pydantic, Uvicorn, SQLAlchemy.
* **Base de Datos:** PostgreSQL con extensión `pgvector`.
* **Autenticación y Seguridad:** JWT, Passlib, bcrypt.
* **Inteligencia Artificial:** Integración con API de LLM para tutor conversacional y servicio de reconocimiento de voz (Web Speech API / Whisper).
* **Infraestructura:** Docker, Docker Compose, Nginx.
* **Herramientas de Desarrollo:** Git, GitHub, Postman, Swagger/OpenAPI.

*Fin del Documento SRS - Conect.World*