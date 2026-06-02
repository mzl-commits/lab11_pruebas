# Conclusiones del Laboratorio 11: Pruebas Unitarias con JUnit 5 y TDD

1. **Efectividad del Ciclo TDD (Red → Green → Refactor):**
   El desarrollo guiado por pruebas garantiza que todo código de producción escrito esté justificado por una necesidad de negocio previa (especificada en una prueba). Esto reduce la cantidad de código innecesario o redundante y asegura una cobertura de pruebas del 100%.

2. **Estructura AAA (Arrange, Act, Assert):**
   Adoptar una estructura estándar para organizar las pruebas facilita la lectura y el mantenimiento de los tests. Permite identificar claramente qué se está configurando (Arrange), qué acción se está ejecutando (Act) y qué resultado se está validando (Assert).

3. **Facilidad de Refactorización:**
   Contar con un arnés de pruebas automatizadas da al desarrollador la seguridad para realizar mejoras de diseño en el código (como la eliminación de números mágicos o la optimización de algoritmos) sin temor a introducir regresiones, ya que cualquier fallo se detectaría inmediatamente.

4. **Uso de JUnit 5:**
   Las anotaciones como `@BeforeEach` garantizan la independencia de las pruebas limpiando el estado antes de cada ejecución, mientras que `@DisplayName` y `@Test` permiten que los reportes de pruebas actúen como documentación viva y legible del comportamiento del sistema.
