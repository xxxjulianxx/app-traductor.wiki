* * 1. Problema desde la mirada del desarrollo de software
* * Problema:
* * Muchos usuarios que intentan aprender un nuevo idioma abandonan el proceso debido a la falta de motivación y constancia. Los métodos tradicionales no fomentan la continuidad ni generan recompensas inmediatas, lo que disminuye el compromiso.

* * 2. Objetivos y Restricciones de negocio
* * Objetivo general:
* * Desarrollar una app gamificada para el aprendizaje de idiomas que fomente la constancia a través de retos rápidos, niveles y recompensas.

* * Objetivos específicos:

* *        Crear juegos tipo quiz que permitan practicar vocabulario y gramática.

* * Diseñar un sistema de niveles que recompense el progreso del usuario.

* * Garantizar una experiencia fluida en móviles.

* * Restricciones de negocio:

* * Tiempo de desarrollo limitado al semestre.

* * La app debe funcionar sin necesidad de conexión a internet (usando LocalStorage).

* * No se usará backend inicialmente.

* * 3. Restricción de tecnología
* * Lenguaje: JavaScript
* * Frameworks/librerías: Next.js (React), LocalStorage
* * (React Native opcional para versión móvil)

* * 4. Historias de usuario con criterios de aceptación
* * HU1: Como usuario quiero jugar quizzes rápidos para practicar vocabulario, para mantenerme motivado diariamente.

* * Criterio: El quiz debe tener mínimo 5 preguntas.

* * Criterio: Mostrar retroalimentación inmediata (correcto/incorrecto).

* * HU2: Como usuario quiero ganar recompensas por completar quizzes, para sentir progreso.

* * Criterio: Al completar un quiz, se actualiza la puntuación y se desbloquea una recompensa visual.

* * HU3: Como usuario quiero ver mi nivel actual, para saber cuánto he avanzado.

* * Criterio: El sistema debe mostrar el nivel basado en puntos acumulados.

* * 5. ASRs (Quality Attributes)
* *  Tiempo de respuesta: Todas las interacciones (cargar un quiz, responder, ver puntuación) deben tomar menos de 1 segundo.

* *  Usabilidad móvil: La interfaz debe estar optimizada para pantallas pequeñas y ser intuitiva al tacto.

* * 6. Arquitectura de software (Frontend sin backend)
* * Framework: Next.js (modo SPA/PWA si se desea convertir en app)

* * Componentes principales:

* * <QuizGame />: Lógica del juego tipo quiz

* * <RewardSystem />: Sistema de niveles y recompensas

* * <UserProgress />: Mostrar progreso del usuario

* * Estado y datos: LocalStorage para guardar progreso, puntos y niveles.

* * Routing: /quiz, /progreso, /recompensas

* * Diseño UI: Mobile-first con CSS modules o Tailwind

* * 7. MVP funcional (prototipo inicial)
* * En la siguiente fase te entregaré la carpeta zip con un MVP funcional en Next.js con:

* * Un quiz de ejemplo

* * Sistema de puntos

* * Recompensa visual simple

* * Guardado de progreso en LocalStorage

* * 8. Tecnologías, herramientas y conceptos aplicados
* * Lenguaje: JavaScript (ES6+)

* * Framework: Next.js

* * Almacenamiento: LocalStorage

* * UI/UX: Mobile-first design

* * Conceptos: Componentes reutilizables, rutas, hooks (useState, useEffect), separación de lógica y presentación