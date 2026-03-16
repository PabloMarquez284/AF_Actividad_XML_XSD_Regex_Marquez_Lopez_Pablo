# AF_Actividad_XML_XSD_Regex_Marquez_Lopez_Pablo
# Validación de Registro de Usuarios (XML & XSD)

Este proyecto implementa un sistema de validación de datos para un registro de usuarios utilizando esquemas XML (XSD). Se han definido restricciones específicas para asegurar la integridad de la información personal.

## Estructura del Proyecto
* **Usuarios.xml**: Contiene los datos de ejemplo del usuario (nombre, contraseña, email, teléfono y código postal).
* **Usuarios.xsd**: Define las reglas de validación y tipos de datos obligatorios.
* **Grabacion de Pantalla.mp4**: Demostración visual de la validación de las expresiones regulares (Regex) utilizadas.

## Restricciones y Validaciones Implementadas

Para garantizar que los datos sean correctos, se han aplicado las siguientes restricciones:
1.  **Nombre de Usuario**: Debe tener entre 5 y 20 caracteres, permitiendo letras, números, puntos y guiones bajos.
2.  **Contraseña**: Longitud mínima de 4 y máxima de 7 caracteres (letras y números).
3.  **Email**: Validación mediante expresión regular para asegurar la presencia del símbolo `@` y un dominio válido.
4.  **Teléfono**: Formato específico de 9 dígitos separados por espacios o guiones (ej. `XXX XXX XXX`).
5.  **Código Postal**: Debe contener exactamente 5 dígitos numéricos.

## Implementación Técnica
El archivo XML está vinculado al esquema XSD mediante el atributo 'xsi:noNamespaceSchemaLocation'. Las validaciones se han probado individualmente utilizando herramientas de expresiones regulares para asegurar que los patrones bloqueen entradas de datos incorrectas.
