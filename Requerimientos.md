# Requerimientos funcionales
- El modelo Qwen2.5, mediante SWE-Agent, debe generar una propuesta de solución al issue
- El sistema debe permitir la autenticación segura del agente SWE-Agent con las credenciales necesarias para acceder a los repositorios de GitHub autorizados.
- El sistema debe ser capaz de leer y extraer automáticamente los issues abiertos en un repositorio de GitHub, filtrando aquellos que están etiquetados con términos como OOP, refactor, o code style.
- El sistema debe analizar el código fuente asociado al issue utilizando Qwen2.5 para detectar violaciones a principios OOP
- El sistema debe generar una explicación textual (en lenguaje natural) sobre cómo y por qué se ha resuelto el issue
- El sistema debe ser capaz de crear automáticamente un Pull Request con la solución generada para un issue específico
- El sistema debe detectar y manejar repositorios escritos en Python
- El sistema debe registrar en un log todas las acciones realizadas por el SWE-Agent
- El sistema debe ejecutar pruebas automáticas (unitarias o de integración) si están disponibles, para validar que la solución generada no rompe la funcionalidad existente.
- El sistema debe permitir que los usuarios den retroalimentación sobre la calidad de las soluciones generadas
- El sistema debe notificar a los usuarios cada vez que se cree un PR o se realicen comentarios automáticos en su issue.


# Requerimientos no funcionales
- El sistema debe estar disponible en todo momento
- El sistema debe ser capaz de analizar y proponer soluciones a un issue en menos de 2 minutos en al menos el 35% de los casos
- Toda comunicación con la API de GitHub debe estar autenticada
- Las llamadas al modelo Qwen2.5 fine-tuned deben estar sujetas a control de tasa (rate limiting) para evitar sobrecarga
- El sistema debe cumplir con las políticas de uso de GitHub, así como con normativas de privacidad de datos y uso ético de inteligencia artificial.
- El sistema debe ser capaz de recuperar su estado anterior tras fallos inesperados
- El sistema debe permitir la actualización del modelo Qwen2.5 o la versión de SWE-Agent sin requerir reconfiguración del sistema completo.
- El sistema debe soportar comentarios y documentación generada en inglés
Las respuestas generadas por Qwen2.5 deben tener una tasa de errores (cambios que rompen el código o no siguen principios OOP) menor al 5%
- El código del sistema debe seguir un estilo modular y documentado para facilitar su mantenimiento