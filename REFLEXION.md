# Reflexión sobre el desarrollo guiado por pruebas (TDD)

## Pregunta:
**¿Qué hubiera pasado si hubieras escrito el código de `CartService` completo antes de las pruebas? ¿Qué habrías perdido?**

---

### Lo que se habría perdido (Pérdidas clave):

1. **El diseño centrado en el cliente (API Usability):**
   Al escribir las pruebas primero, actuamos como el primer consumidor de nuestro propio código. Esto nos obliga a diseñar una API limpia y fácil de usar. Si hubiéramos escrito `CartService` primero, podríamos haber diseñado métodos difíciles de probar o con firmas complejas.

2. **La garantía de testabilidad (Testability):**
   Escribir código de producción primero a menudo lleva a un acoplamiento fuerte y dependencias difíciles de simular. Con TDD, el código nace siendo 100% testable por definición.

3. **Prevención del sobrediseño (YAGNI - You Aren't Gonna Need It):**
   El ciclo TDD nos obliga a escribir únicamente el código necesario para hacer pasar la prueba actual (Green). Si hubiéramos programado `CartService` completo desde el inicio, probablemente habríamos agregado lógica innecesaria, validaciones redundantes o características adicionales que complican el mantenimiento sin aportar valor inmediato.

4. **El flujo de retroalimentación inmediata (Fast Feedback Loop):**
   Con TDD, sabíamos exactamente cuándo un cambio rompía algo (Red) y cuándo estaba correcto (Green). Sin pruebas unitarias paso a paso, habríamos tenido que escribir todo el código y luego pasar un largo periodo depurando múltiples métodos a la vez, haciendo más difícil rastrear el origen de los fallos.

5. **Confianza en la refactorización (Safety Net):**
   Durante la Iteración 6, pudimos refactorizar el uso de *magic numbers* a constantes con la absoluta certeza de que no rompimos el comportamiento existente, ya que la suite de pruebas validaba el comportamiento en segundos. Escribir las pruebas al final reduce la motivación de refactorizar por miedo a romper algo sin darse cuenta.
