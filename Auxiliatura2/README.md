# Examen / Práctica - JavaScript y DOM

Este repositorio contiene la resolución de dos ejercicios prácticos enfocados en lógica algorítmica matemática y manipulación interactiva de la interfaz gráfica (DOM).

---

## 📋 Contenido de los Ejercicios

### 🧠 Ejercicio 1: Lógica Algorítmica (2.5 pts)
* **Objetivo:** Evaluar el uso de estructuras repetitivas y operaciones matemáticas básicas para resolver un problema lógico.
* **Solución:** Se diseñó una función que recibe un número entero positivo y lo descompone numéricamente dígito por dígito utilizando un bucle `while` junto con los operadores de residuo (`% 10`) y división entera (`Math.floor`). Cada dígito se almacena en un arreglo y se retorna la suma total.
* **⚠️ Restricción cumplida:** No se convierte el número a cadena de texto (`String`) en ningún momento del proceso.

### 🖥️ Ejercicio 2: Arreglos y Renderizado del DOM (2.5 pts)
* **Objetivo:** Evaluar la sincronización entre una estructura de datos (arreglo) y la interfaz gráfica.
* **Solución:** Se implementó un documento HTML con un campo de texto y un botón "Agregar". Al hacer clic, el valor se inserta en un arreglo global vacío. Inmediatamente después, se limpia la lista ordenada (`<ol>`) en el HTML y se itera sobre el arreglo completo para regenerar y mostrar los elementos (`<li>`) actualizados. El campo de texto se limpia automáticamente tras cada inserción.

---

## 🛠️ Instrucciones de Ejecución

1. Descarga o clona este repositorio en tu computadora.
2. Abre el archivo `inedex.html` en tu navegador web de preferencia (Chrome, Edge, Firefox, etc.).
3. **Para verificar el Ejercicio 1:** Abre las herramientas de desarrollador presionando `F12` (o clic derecho -> Inspeccionar) y dirígete a la pestaña **Consola** (*Console*). Ahí verás reflejada la descomposición y la suma automática del número de prueba.
4. **Para verificar el Ejercicio 2:** Interactúa directamente con el campo de texto y el botón en la pantalla para ver cómo se genera la lista dinámica.