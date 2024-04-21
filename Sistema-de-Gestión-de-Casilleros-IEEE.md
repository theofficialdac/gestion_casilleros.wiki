## Descripción del Sistema

Este sistema proporciona una plataforma integral para la gestión de casilleros de IEEE en la Universidad de Chile, facilitando a los estudiantes y personal la reserva y gestión de espacios de almacenamiento, así como la participación en actividades y eventos de la rama estudiantil.

## Funcionalidades Principales

### Registro y Autenticación de Usuarios

- **Registro de Usuario**: Los usuarios pueden registrarse utilizando su correo electrónico, Google, Apple o Facebook. Durante el registro, deben proporcionar su nombre, apellido, RUT, correo electrónico y su relación con la universidad.
- **Autenticación**: Los usuarios pueden iniciar sesión utilizando sus credenciales registradas o a través de OAuth con Google, Apple o Facebook.

### Gestión de Casilleros

- **Visualización de Disponibilidad**: Los casilleros disponibles se muestran en la interfaz, permitiendo a los usuarios ver los que están ocupados y los disponibles.
- **Reserva de Casilleros**: Los usuarios pueden reservar casilleros disponibles ingresando al sistema. La reserva está sujeta a autenticación y validación de la cuenta del usuario.
- **Contratos de Arrendamiento**: Al seleccionar un casillero, los usuarios pueden elegir entre contratos semestrales o anuales, revisar y aceptar los términos del contrato generado automáticamente basado en su información de perfil.

### Integración con Actividades de IEEE

- **Participación en Eventos**: Los usuarios pueden inscribirse para participar en talleres, charlas y otros eventos con aforo limitado.
- **Gestión de Voluntariados y Membresías**: Los usuarios pueden optar por ser voluntarios o miembros, necesitando registrar su número de membresía de IEEE si eligen ser miembros.

### Sistema de Pago y Notificaciones

- **Opciones de Pago**: Los pagos pueden realizarse mediante transferencia directa o en efectivo. Se envían notificaciones a los administradores para verificar y confirmar el pago antes de activar el arriendo.
- **Certificados y Confirmaciones**: Los usuarios reciben certificados oficiales de IEEE por su participación y pueden acceder a estos y a los contratos desde su perfil.

### Contacto y Soporte

- **Contacto Directo**: Los usuarios registrados pueden contactar directamente con la administración a través de la plataforma, facilitando la gestión de consultas y solicitudes.
- **Formulario de Contacto General**: Los no usuarios pueden enviar mensajes a través de un formulario disponible en la plataforma.

## Arquitectura Técnica

- **Frontend**: Desarrollado en HTML, CSS y JavaScript.
- **Backend**: Implementado usando Django para manejar la lógica del servidor, autenticación y operaciones de la base de datos.
- **Base de Datos**: PostgreSQL, utilizado para almacenar datos de usuarios, casilleros, contratos y participaciones en eventos.

## Instalación y Configuración

```bash
# Clonar el repositorio
git clone https://github.com/theofficialdac/gestion_casilleros.git

# Instalar dependencias
pip install -r requirements.txt

# Configurar la base de datos en settings.py
# Realizar migraciones
python manage.py migrate

# Iniciar el servidor
python manage.py runserver
```

## Contribución
Las contribuciones son bienvenidas, y se anima a los contribuyentes a forkear el repositorio, crear una rama para cada característica o mejora, realizar cambios y luego enviar un pull request.

## Licencia
Este proyecto está licenciado bajo la Licencia MIT.

Este documento proporciona una visión general completa y organizada del sistema, ideal para nuevos desarrolladores, usuarios o cualquier persona interesada en entender o contribuir al proyecto. Puedes personalizar y expandir cada sección según sea necesario para adaptarse mejor a las características específicas y los detalles técnicos de tu sistema.

