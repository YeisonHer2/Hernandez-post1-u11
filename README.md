Post1-U11 – Refactorización y Mejora de Calidad del Código
Introducción

En este laboratorio se trabajó sobre un servicio de gestión de pedidos desarrollado con Spring Boot. El objetivo principal fue identificar problemas de diseño y mantenibilidad detectados por SonarQube, aplicar técnicas de refactorización y evaluar el impacto de los cambios mediante un nuevo análisis de calidad.

Durante el proceso se abordaron problemas relacionados con métodos extensos, exceso de responsabilidades en una misma clase y un alto nivel de acoplamiento entre componentes.

Objetivos
Identificar los principales code smells presentes en el proyecto.
Reducir la complejidad ciclomática del método principal de procesamiento de pedidos.
Aplicar técnicas de refactorización recomendadas por SonarQube.
Mejorar la organización del código mediante una distribución adecuada de responsabilidades.
Comparar las métricas obtenidas antes y después de la refactorización.
Tecnologías Utilizadas
Java 21
Spring Boot 3.5
Maven
H2 Database
SonarQube Community Edition
JaCoCo
GitHub
Situación Inicial

El análisis inicial realizado con SonarQube permitió identificar varios problemas de mantenibilidad dentro de la clase PedidoService.

Entre los hallazgos más importantes se encontraron:

Dependencias inyectadas directamente mediante @Autowired.
Método procesarPedido() con múltiples responsabilidades.
Lógica de validación mezclada con reglas de negocio.
Procesamiento de descuentos dentro del mismo método principal.
Notificaciones implementadas directamente en la clase de servicio.
Uso de System.out.println() para registrar eventos.
Métricas Iniciales
Métrica	Valor
Complejidad Ciclomática	12
Code Smells	5
Technical Debt Ratio	4.1%
Evidencia Inicial










Refactorizaciones Aplicadas
Separación de Responsabilidades

La lógica de notificaciones fue trasladada a una clase independiente llamada NotificacionService, permitiendo que PedidoService se concentre únicamente en el procesamiento de pedidos.

Inyección por Constructor

Se eliminó la inyección mediante campos y se implementó inyección por constructor, facilitando las pruebas y reduciendo el acoplamiento.

Descomposición del Método Principal

El método procesarPedido() fue dividido en varios métodos con responsabilidades específicas:

calcularTotal()
aplicarDescuento()
notificarCliente()
persistirPedido()

Esto permitió reducir la complejidad del método principal y mejorar la legibilidad.

Implementación de Value Objects

Se incorporaron objetos de valor para encapsular información relacionada con el cliente y el pedido:

DatosCliente
Direccion
LineaPedido
CodigoDescuento

Con esto se redujo la cantidad de parámetros y se mejoró la cohesión del diseño.

Sustitución de Salidas por Consola

Las instrucciones System.out.println() fueron reemplazadas por registros utilizando SLF4J Logger, proporcionando un mecanismo más adecuado para aplicaciones empresariales.

Resultados Obtenidos

Después de aplicar las mejoras se ejecutó nuevamente el análisis en SonarQube.

Métricas Finales
Métrica	Antes	Después
Complejidad Ciclomática	12	8
Code Smells	5	0
Technical Debt Ratio	4.1%	0.4%

Los resultados muestran una reducción significativa de problemas de mantenibilidad y una mejora general en la estructura del proyecto.

