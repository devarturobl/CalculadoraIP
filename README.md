# Documentación de la Calculadora IP

Esta calculadora IP ha sido diseñada y programada por **MTI. José Arturo Bustamante Lazcano** para la materia de **Redes de Computadora**, en el semestre enero-junio de 2025, en el ITSSNA.

# Despliegue de la aplicacion
consulta nuestra aplicacion en: https://calculadora-ip-omega.vercel.app/
![URL Vercel](image.png)

## Propósito y Uso

La Calculadora IP es una herramienta interactiva diseñada para facilitar el cálculo y la comprensión de los parámetros fundamentales de las redes IP. Permite a estudiantes y profesionales de redes determinar rápidamente la dirección de red, la dirección de broadcast, el rango de hosts utilizables, la máscara de subred y otra información relevante a partir de una dirección IP y una máscara (en formato CIDR o decimal).

### Cómo Usar:

1.  **Introducir Dirección IP:** En el campo "Dirección IP", ingrese una dirección IP válida (ej. `192.168.1.1`).
2.  **Introducir Máscara:** En el campo "Máscara", ingrese la máscara de subred. Puede ser en formato CIDR (ej. `24` para `/24`) o en formato decimal punteado (ej. `255.255.255.0`).
3.  **Resultados Automáticos:** La calculadora actualizará automáticamente los resultados en la tabla y en las secciones de "Información de Hosts" y "Detalles de Red" a medida que se ingresan los datos.

## Características Principales

*   **Cálculo Integral:** Determina la dirección de red, dirección de broadcast, máscara de subred, máscara wildcard, rango de direcciones IP utilizables para hosts, y el número total de hosts por subred.
*   **Representación Binaria:** Muestra la representación binaria de cada parámetro clave, diferenciando visualmente los bits de red y los bits de host para una mejor comprensión.
*   **Soporte CIDR y Máscara Decimal:** Acepta la máscara de subred tanto en notación CIDR (ej. /24) como en formato decimal punteado (ej. 255.255.255.0).
*   **Validación de Entrada:** Incluye validación básica para direcciones IP y máscaras de subred, mostrando mensajes de error claros en caso de entradas inválidas.
*   **Estadísticas Detalladas:** Proporciona estadísticas adicionales como la clase de red (A, B, C, D/E) y si la dirección IP pertenece a un rango privado o público.
*   **Interfaz de Usuario Intuitiva:** Desarrollada con Tailwind CSS para una interfaz limpia, moderna y responsiva.
*   **Manejo de Casos Especiales:** Considera casos especiales como subredes /31 y /32 para el cálculo de hosts.

