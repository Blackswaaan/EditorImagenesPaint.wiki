### Permitir la creación de capas en el lienzo

## Identificación

| Campo | Información|
|-------|------------|
|Autor | Angie N. Gonzalez S.           |
|Nombre |   Permitir la creación de capas en el lienzo          |
|Descripción | Permitir la creación y modificación de las capas en el lienzo     |
|Datos entrada |  N/A          |
|Datos salida |   N/A            |
|Actor |  Usuario          |
| Requerimiento base  |   |
|Precondiciones |  Debe existir un lienzo de trabajo          |
|Postcondiciones  |            |
|Mockup |   ![Capas](https://user-images.githubusercontent.com/79288789/116623762-596dc580-a90c-11eb-8cb2-5263665a06a1.PNG)       |

## Flujo

|Autor | Sistema  |
|-------|------------|
| 1. Hacer click sobre botón "Capas"  | 2. Validar la existencia de un lienzo de trabajo  |
|            |  3. Crear una capa sobre el lienzo de trabajo         |

## Excepciones

|Paso | Solución |
|-------|------------|
| 2. El lienzo de trabajo no existe  | 2.1 No crea una capa   |
|    |  2.2 Crea un lienzo por defecto de color blanco |
