# Sistema de Oficialía Mayor

Sistema web completo para la gestión de meritorios de una institución, desarrollado con Node.js, Express y MySQL.

## Características

- 🔐 **Sistema de login seguro** con autenticación de usuarios
- 📊 **Dashboard moderno** con interfaz en modo oscuro
- 🔍 **Búsqueda en tiempo real** de meritorios
- ➕ **CRUD completo** (Crear, Leer, Actualizar, Eliminar)
- 📱 **Diseño responsive** para dispositivos móviles
- 🗃️ **Base de datos MySQL** con estructura optimizada

## Tecnologías Utilizadas

- **Backend**: Node.js + Express.js
- **Base de Datos**: MySQL
- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Autenticación**: bcryptjs para encriptación de contraseñas
- **Sesiones**: express-session

## Requisitos Previos

1. **Node.js** (versión 14 o superior)
2. **MySQL** (versión 5.7 o superior)
3. **Navegador web moderno**

## Instalación y Configuración

### 1. Clonar el repositorio
```bash
git clone <repositorio>
cd sistema-oficialia-mayor
```

### 2. Instalar dependencias
```bash
npm install
```

### 3. Configurar base de datos MySQL

Asegúrate de que MySQL esté corriendo con la siguiente configuración:
- **Usuario**: root
- **Contraseña**: 123456
- **Host**: localhost

La aplicación creará automáticamente:
- La base de datos `oficialia_mayor`
- Las tablas `usuarios` y `meritorios`
- Un usuario por defecto: `admin` / `admin123`

### 4. Iniciar la aplicación
```bash
npm start
```

O para desarrollo:
```bash
npm run dev
```

### 5. Acceder al sistema

Abre tu navegador y visita:
```
http://localhost:3000
```

## Credenciales de Acceso

**Usuario por defecto:**
- Usuario: `admin`
- Contraseña: `admin123`

## Estructura del Proyecto

```
sistema-oficialia-mayor/
├── server.js              # Servidor principal y API
├── package.json           # Dependencias del proyecto
├── public/                # Archivos estáticos
│   ├── login.html         # Página de inicio de sesión
│   └── dashboard.html     # Dashboard principal
└── README.md              # Este archivo
```

## Funcionalidades del Sistema

### 🔐 Login
- Autenticación segura con contraseñas encriptadas
- Manejo de sesiones
- Validación de campos obligatorios
- Opción de mostrar/ocultar contraseña

### 📊 Dashboard Principal
- Listado de meritorios con paginación
- Búsqueda en tiempo real por nombre, secretaría o folio
- Estados visuales (Activo/Baja)
- Acciones rápidas de editar y eliminar

### ➕ Gestión de Meritorios
- Formulario único para crear y editar
- Validación de campos obligatorios
- Campos disponibles:
  - Nombre
  - Secretaría
  - Fecha de ingreso
  - Fecha de nacimiento
  - Descripción (opcional)
  - Estado (Activo/Baja)

## API Endpoints

### Autenticación
- `POST /api/login` - Iniciar sesión
- `POST /api/logout` - Cerrar sesión

### Meritorios
- `GET /api/meritorios` - Obtener todos los meritorios
- `POST /api/meritorios` - Crear nuevo meritorio
- `PUT /api/meritorios/:id` - Actualizar meritorio
- `DELETE /api/meritorios/:id` - Eliminar meritorio

## Estructura de la Base de Datos

### Tabla: usuarios
```sql
CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    usuario VARCHAR(50) UNIQUE NOT NULL,
    contraseña VARCHAR(255) NOT NULL,
    creado_en TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Tabla: meritorios
```sql
CREATE TABLE meritorios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    secretaria VARCHAR(100) NOT NULL,
    fecha_ingreso DATE NOT NULL,
    fecha_nacimiento DATE NOT NULL,
    descripcion TEXT,
    estado VARCHAR(20) DEFAULT 'Activo',
    creado_en TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    actualizado_en TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

## Características de Diseño

- **Modo oscuro elegante** con gradientes modernos
- **Efectos glassmorphism** para un look profesional
- **Animaciones sutiles** sin sobrecargar la interfaz
- **Diseño responsive** que se adapta a cualquier dispositivo
- **Mensajes de error/éxito** claros y visibles
- **Estados de carga** para mejor experiencia de usuario

## Solución de Problemas

### Problemas Comunes

1. **Error de conexión a MySQL**
   - Verifica que MySQL esté corriendo
   - Confirma la contraseña (123456)
   - Asegúrate de que el usuario root tenga permisos

2. **Puerto en uso**
   - Cambia el puerto en la variable PORT o cierra el proceso que usa el puerto 3000

3. **Dependencias no encontradas**
   - Ejecuta `npm install` para instalar todas las dependencias

### Logs de la Aplicación

La aplicación mostrará en consola:
- Estado del servidor
- Inicialización de la base de datos
- Creación de usuario por defecto
- Errores de conexión

## Seguridad

- Contraseñas encriptadas con bcrypt
- Manejo seguro de sesiones
- Validación de entrada de datos
- Protección contra inyección SQL con parámetros preparados

## Desarrollo

Para modificar o extender el sistema:

1. **Backend**: Editar `server.js`
2. **Frontend**: Editar archivos en `/public/`
3. **Estilos**: CSS está incluido en los archivos HTML
4. **Base de datos**: La estructura se crea automáticamente

## Licencia

MIT License - Puedes usar este proyecto para fines comerciales o personales.

---

**Desarrollado con ❤️ para la Oficialía Mayor**
