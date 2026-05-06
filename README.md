## 🧪 Estrategia de Testing Implementada
La clase `ProductoServiceImplTest` cubre los siguientes escenarios:
1. **Pruebas de Casos Exitosos (Happy Path):** Verificación de creación y búsqueda de productos con datos válidos.
2. **Pruebas Parametrizadas (`@ParameterizedTest`):** Validación exhaustiva de reglas de negocio inyectando múltiples valores nulos, vacíos y negativos (ej. validación de precios y nombres).
3. **Verificación de Comportamiento:** Uso de `verifyNoInteractions()` para asegurar que el repositorio de base de datos no es invocado si la validación de dominio falla.
4. **Captura de Argumentos (`ArgumentCaptor`):** Inspección de los objetos transformados (como la normalización de espacios en el nombre del producto) justo antes de ser enviados a la base de datos simulada.

## 📸 Evidencia de Ejecución
*(La suite de pruebas ejecuta correctamente validando todos los escenarios de negocio y de borde, alcanzando el BUILD SUCCESS).*

<img width="1216" height="465" alt="image" src="https://github.com/user-attachments/assets/cea62071-124d-4fc7-93ed-2227abb2ec7c" />


## 🧑‍💻 Autor
* **Nombre**: Juan Diego Contreras Garcia
* **Institución**: Universidad Francisco de Paula Santander (UFPS)
* **Programa**: Ingeniería de Sistemas - 2026

