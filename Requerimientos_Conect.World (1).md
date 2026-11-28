[ConectWorld_SRS.md](https://github.com/user-attachments/files/35559278/ConectWorld_SRS.md)
# Conect.World - Especificación de Requerimientos de Software (SRS)

![Logo Conect.World](logo_connect_world.jpg)

## 1. Encabezado e Identidad

- **Nombre del Proyecto:** Conect.World
- **Integrantes:**
  - Melany Terán
  - Paula Núñez
  - Evelyn Mena
- **Fecha:** 14 de octubre de 2026

## 2. Introducción y Alcance

### Descripción General del Problema

El aprendizaje de idiomas mediante plataformas digitales presenta dificultades relacionadas con la práctica constante, la identificación de errores frecuentes y el seguimiento del progreso del estudiante. Muchas aplicaciones proporcionan únicamente ejercicios estáticos que no permiten personalizar la experiencia de aprendizaje según las necesidades individuales de cada usuario.

Conect.World busca ofrecer una plataforma web educativa para el aprendizaje de idiomas que permita a los estudiantes practicar vocabulario, gramática, comprensión lectora y escritura mediante actividades interactivas. El sistema analizará el rendimiento del usuario y generará recomendaciones de estudio personalizadas basadas en los errores detectados.

Además, la plataforma incorporará mecanismos de gamificación, seguimiento del progreso y técnicas de repetición espaciada para mejorar la retención de conocimientos y aumentar la motivación de los usuarios.

### Objetivo del Sistema

Desarrollar una plataforma web orientada al aprendizaje de idiomas que permita a los estudiantes mejorar sus habilidades lingüísticas mediante ejercicios interactivos, evaluaciones automatizadas, generación de material de refuerzo y seguimiento continuo del progreso académico.

### Alcance

#### Incluye

- Aprendizaje de inglés e italiano.
- Ejercicios de gramática.
- Ejercicios de vocabulario.
- Comprensión lectora.
- Actividades de escritura.
- Generación automática de flashcards.
- Sistema de repetición espaciada (SRS).
- Gamificación.
- Dashboard de progreso.
- Gestión de usuarios.

#### Alcance Negativo

- Videollamadas con profesores.
- Traducción automática completa de textos.
- Certificaciones oficiales.
- Procesamiento de pagos.
- Redes sociales.
- Aplicación móvil nativa.
- Chat conversacional basado en IA.
- Reconocimiento de voz en tiempo real.

## 3. Requerimientos Funcionales

- RF-01 Registro de Usuario.
- RF-02 Inicio de Sesión.
- RF-03 Recuperación de Contraseña.
- RF-04 Gestión de Perfil.
- RF-05 Selección de Idioma.
- RF-06 Práctica de Escritura Guiada.
- RF-07 Corrección Gramatical.
- RF-08 Corrección de Vocabulario.
- RF-09 Historial de Actividades.
- RF-10 Evaluación Automática.
- RF-11 Retroalimentación de Aprendizaje.
- RF-12 Comprensión Lectora.
- RF-13 Recomendaciones de Estudio.
- RF-14 Generación de Flashcards.
- RF-15 Gestión de Flashcards.
- RF-16 Repetición Espaciada.
- RF-17 Registro de Progreso.
- RF-18 Sistema de Puntos.
- RF-19 Sistema de Logros.
- RF-20 Rachas de Estudio.
- RF-21 Dashboard de Progreso.
- RF-22 Panel Administrativo.

## 4. Requerimientos No Funcionales

- RNF-01 Tiempo de respuesta menor a 3 segundos.
- RNF-02 Disponibilidad mínima del 99%.
- RNF-03 Contraseñas cifradas con bcrypt.
- RNF-04 Gestión de sesiones mediante JWT.
- RNF-05 Comunicación HTTPS.
- RNF-06 Compatibilidad con Chrome, Firefox, Edge y Safari.
- RNF-07 Diseño responsive.
- RNF-08 Accesibilidad WCAG 2.1 AA.

## 5. Casos de Uso

### CU-01 Registrarse

**Actor:** Estudiante

**Precondición:** No tener una cuenta registrada.

**Flujo Principal:**
1. Accede al formulario.
2. Ingresa datos.
3. El sistema valida.
4. Se crea la cuenta.

**Flujo Alternativo:**
- El correo ya existe.

**Criterio de Aceptación:**
- Dado que el usuario no tiene cuenta.
- Cuando completa correctamente el formulario.
- Entonces el sistema crea la cuenta.

### CU-02 Iniciar Sesión

**Actor:** Estudiante

**Precondición:** Cuenta registrada.

**Flujo Principal:**
1. Ingresa credenciales.
2. El sistema valida.
3. Accede al sistema.

**Flujo Alternativo:**
- Credenciales incorrectas.

**Criterio de Aceptación:**
- Dado que existe una cuenta válida.
- Cuando ingresa credenciales correctas.
- Entonces el sistema inicia sesión.

## 6. Stack Tecnológico

- Frontend: Svelte 5, SvelteKit, TypeScript, TailwindCSS.
- Backend: Python, FastAPI.
- Base de Datos: PostgreSQL.
- Seguridad: JWT, bcrypt.
- Infraestructura: Docker, Nginx.
