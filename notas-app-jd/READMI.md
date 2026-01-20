1️⃣ DOM (Document Object Model)
🔹 ¿Qué es el DOM?

El DOM es la representación del HTML como un árbol de objetos que JavaScript puede leer y modificar.

👉 Gracias al DOM, JavaScript puede:

Cambiar texto

Cambiar estilos

Crear o eliminar elementos

Reaccionar a acciones del usuario

📌 Sin el DOM, JavaScript no podría interactuar con la página.

🔹 Ejemplo de usabilidad real

Escenario: Cambiar el texto de un botón cuando el usuario hace clic.

HTML
<button id="btnSaludo">Saludar</button>
<p id="mensaje"></p>

JavaScript
const boton = document.getElementById("btnSaludo");
const mensaje = document.getElementById("mensaje");

boton.addEventListener("click", () => {
  mensaje.textContent = "¡Hola! Bienvenido a la página 😊";
 });

🔹 ¿Qué está pasando?

document → representa la página

getElementById → accede a un nodo del DOM

textContent → modifica el contenido del HTML

📌 Uso real: Interfaces dinámicas, formularios, mensajes al usuario, validaciones.


==============================================
==============================================

2️⃣ Local Storage
🔹 ¿Qué es?

localStorage permite guardar información en el navegador de forma persistente.

✔️ Los datos:

NO se borran al cerrar el navegador

Permanecen hasta que el usuario los elimine

📌 Ideal para preferencias del usuario.

🔹 Ejemplo de usabilidad real

Escenario: Guardar el nombre del usuario para recordarlo cuando vuelva.

JavaScript
// Guardar el nombre
localStorage.setItem("nombreUsuario", "Carlos");

// Obtener el nombre
const nombre = localStorage.getItem("nombreUsuario");

console.log(nombre); // Carlos

Uso en la interfaz
const saludo = document.getElementById("saludo");

const nombreGuardado = localStorage.getItem("nombreUsuario");

if (nombreGuardado) {
  saludo.textContent = `Bienvenido de nuevo, ${nombreGuardado}`;
}


📌 Usos comunes:

Modo oscuro

Idioma preferido

Carrito de compras

Datos del usuario


=====================================================
=====================================================

4️⃣ Eventos en el DOM
🔹 ¿Qué son los eventos?

Los eventos son acciones que ocurren en la página:

Click

Escribir (keydown)

Enviar formulario (submit)

Mover el mouse

JavaScript escucha esos eventos y ejecuta código.

🔹 Ejemplo de usabilidad real

Escenario: Validar un input mientras el usuario escribe.

HTML
<input type="text" id="nombre" placeholder="Escribe tu nombre">
<p id="error"></p>

JavaScript
const input = document.getElementById("nombre");
const error = document.getElementById("error");

input.addEventListener("input", () => {
  if (input.value.length < 3) {
    error.textContent = "El nombre debe tener al menos 3 caracteres";
    error.style.color = "red";
  } else {
    error.textContent = "Nombre válido";
    error.style.color = "green";
  }
});

🔹 ¿Qué aprendiste aquí?

addEventListener escucha eventos

"input" se activa al escribir

Respuesta inmediata al usuario

📌 Usos reales:

Formularios

Juegos

Menús

Apps interactivas