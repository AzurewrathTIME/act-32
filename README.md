# 🎓 Sistema CRUD Modularizado - C++ & Web

¡Bienvenido al sistema de administración de alumnos! Este proyecto implementa un **CRUD completo** (Create, Read, Update, Delete) utilizando un servidor backend en **C++** (con sockets puros y sin frameworks externos) y un frontend en **HTML, CSS y JavaScript**.

Este repositorio corresponde a la **Actividad 32: Organizando el servidor**, donde el código de C++ ha sido refactorizado y dividido en capas lógicas para mejorar su legibilidad y mantenimiento.

---

## 🚀 Características

* **Arquitectura Modular:** Código C++ dividido por capas (Red, HTTP, Aplicación y Datos).
* **Backend en C++:** Servidor HTTP ligero construido desde cero usando sockets POSIX.
* **API RESTful:** Rutas limpias para manejar los recursos (`/api/alumnos`).
* **Persistencia:** Todos los cambios se guardan automáticamente en `usuarios.txt`.
* **Frontend Dinámico:** Interfaz interactiva que se comunica con el servidor mediante `fetch()`.
* **Diseño Personalizado:** Interfaz con fondo animado, paneles translúcidos y botones interactivos.

---

## 🏗️ Arquitectura del Servidor (Modularización)

El archivo `servidor.cpp` ha sido organizado bajo el principio de **"Una función, una responsabilidad"**. El `main` actúa únicamente como orquestador.

Las funciones están agrupadas por capas:

| Capa | Funciones Principales | Responsabilidad |
| :--- | :--- | :--- |
| **Red** | `crearSocketServidor`, `leerPeticionCompleta`, `enviarRespuesta` | Manejo de sockets, puertos y transmisión de bytes. |
| **HTTP** | `extraerMetodo`, `extraerRuta`, `construirRespuesta`, `obtenerMIME` | Parseo del protocolo y formato de la respuesta. |
| **Aplicación**| `manejarAPI`, `servirArchivo` | Enrutamiento (GET, POST, PUT, DELETE) y lógica de endpoints. |
| **Datos** | `cargarAlumnos`, `guardarAlumnos`, `leerArchivo`, `parsearAlumno` | Lectura y escritura en disco (`usuarios.txt`), y parseo de JSON. |

---

## 🛠️ Tecnologías Utilizadas

| Entorno | Tecnologías |
| :--- | :--- |
| **Backend** | C++ (Sockets, `<fstream>`, `<string>`, `<vector>`) |
| **Frontend** | HTML5, CSS3, JavaScript (ES6+) |
| **Persistencia** | Archivo de texto plano (`.txt`) |

---

## 📂 Estructura del Proyecto

```text
Mi-Proyecto/
│
├── servidor.cpp       # Código fuente modularizado del servidor
├── servidor           # Ejecutable compilado
├── usuarios.txt       # Base de datos (se crea automáticamente)
│
├── index.html         # Interfaz gráfica del usuario
├── styless.css        # Estilos, diseño y fondo animado
├── app.js             # Lógica del cliente (Fetch API)
│
├── mi.png             # Logo del sistema
└── fondo.gif          # Imagen de fondo
