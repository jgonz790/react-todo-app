# 📝 React Todo App

Una aplicación web moderna de lista de tareas construida con React y Vite.

## ✨ Características

- ✅ Agregar nuevas tareas
- 🗑️ Eliminar tareas
- ✔️ Marcar tareas como completadas
- 📊 Contador de tareas totales y completadas
- 🎨 Interfaz moderna y responsive
- ⚡ Desarrollo rápido con Vite

## 🛠️ Tecnologías Utilizadas

- **React 18** - Biblioteca de JavaScript para construir interfaces de usuario
- **Vite** - Build tool y dev server ultrarrápido
- **CSS3** - Estilos modernos con transiciones y efectos
- **JavaScript ES6+** - Sintaxis moderna de JavaScript

## 🚀 Instalación y Uso

### Prerrequisitos

- Node.js (versión 16 o superior)
- npm o yarn

### Pasos para ejecutar el proyecto

1. Clonar el repositorio:
```bash
git clone <url-del-repositorio>
cd react-todo-app
```

2. Instalar dependencias:
```bash
npm install
```

3. Ejecutar en modo desarrollo:
```bash
npm run dev
```

4. Abrir en el navegador:
```
http://localhost:5173
```

### Compilar para producción

```bash
npm run build
```

Los archivos compilados estarán en la carpeta `dist/`.

## 📁 Estructura del Proyecto

```
react-todo-app/
├── src/
│   ├── components/
│   │   ├── TodoForm.jsx    # Formulario para agregar tareas
│   │   ├── TodoList.jsx    # Lista de tareas
│   │   └── TodoItem.jsx    # Item individual de tarea
│   ├── App.jsx             # Componente principal
│   ├── App.css             # Estilos de la aplicación
│   ├── index.css           # Estilos globales
│   └── main.jsx            # Punto de entrada
├── public/
├── package.json
└── README.md
```

## 🎯 Conceptos de React Demostrados

Este proyecto implementa los siguientes conceptos fundamentales de React:

- **Hooks**: `useState` para manejo de estado
- **Componentes Funcionales**: Arquitectura basada en componentes
- **Props**: Paso de datos entre componentes padre e hijo
- **Event Handlers**: Manejo de eventos de usuario
- **Renderizado Condicional**: Mostrar diferentes UI según el estado
- **Listas y Keys**: Renderizado eficiente de listas

## 📝 Funcionalidades Técnicas

### Estado y Gestión de Datos

El estado de las tareas se maneja mediante `useState`, almacenando un array de objetos con la estructura:

```javascript
{
  id: Number,
  text: String,
  completed: Boolean
}
```

### Operaciones CRUD

- **Crear**: Agregar nuevas tareas mediante formulario
- **Leer**: Mostrar lista de tareas
- **Actualizar**: Marcar/desmarcar tareas como completadas
- **Eliminar**: Eliminar tareas individuales

## 🎨 Diseño

- Interfaz limpia y moderna
- Gradiente de fondo atractivo
- Animaciones suaves en hover
- Diseño responsive para diferentes tamaños de pantalla
- Feedback visual para tareas completadas

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

## 👤 Autor

Desarrollado como proyecto de aprendizaje de React.
