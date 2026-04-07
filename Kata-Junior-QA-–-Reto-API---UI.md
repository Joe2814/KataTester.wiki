# Automatización de pruebas para Contact List App

## Descripción del proyecto

Este proyecto contiene una suite de pruebas automatizadas para una aplicación web de gestión de contactos.  
El objetivo es validar los flujos principales del sistema, detectar bugs de validación y asegurar que las funcionalidades críticas sigan funcionando después de cambios.

La automatización cubre escenarios como:

- creación de cuenta
- inicio de sesión
- creación de contacto
- actualización de contacto
- eliminación de contacto
- cierre de sesión
- validaciones de campos inválidos

---

## Tecnologías utilizadas

- Java
- Javascript
- Playwright
- Cucumber
- Gherkin
- Page Object Model (POM)

---

## Objetivo de las pruebas

El objetivo principal es comprobar que la aplicación:

- permita crear y gestionar contactos correctamente
- rechace datos inválidos
- mantenga estables los flujos principales

---

## Tipo de pruebas

En este proyecto se manejan principalmente estas pruebas:

### Pruebas funcionales
Validan que cada funcionalidad haga lo que debe hacer según el comportamiento esperado.

### Pruebas negativas
Verifican que el sistema no acepte datos inválidos como email incorrecto, celular inválido o código postal no válido.

### Pruebas de regresión
Aseguran que funcionalidades que ya funcionaban sigan funcionando después de cambios o correcciones.

### Pruebas manuales
Se usan para validaciones exploratorias, visuales y casos que no están cubiertos aún por automatización.

---

## Automatizaciones incluidas

### 1. Registro de usuario
Verifica que un usuario pueda crear una cuenta nueva correctamente.

### 2. Inicio de sesión
Comprueba que el usuario pueda autenticarse con credenciales válidas.

### 3. Creación de contacto
Valida que un contacto nuevo se cree y aparezca en la lista.

### 4. Actualización de contacto
Comprueba que un contacto existente pueda editarse y guardar los nuevos datos.

### 5. Eliminación de contacto
Verifica que un contacto pueda eliminarse correctamente.

### 6. Cierre de sesión
Confirma que el usuario pueda salir de la sesión y volver al login.

### 7. Validaciones del formulario
Prueba que el sistema no acepte datos inválidos como:

- nombre con números
- apellido con números
- email inválido
- celular inválido
- dirección numérica
- ciudad numérica
- estado/provincia numérico
- código postal inválido
- birthdate inválido
- país numérico
---
