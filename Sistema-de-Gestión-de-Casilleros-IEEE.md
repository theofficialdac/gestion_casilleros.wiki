## Introducción

Este sistema proporciona una solución integral para la gestión de casilleros dentro de la Rama Estudiantil IEEE de la Universidad de Chile. Diseñado para facilitar la reserva de casilleros, participación en eventos de IEEE y mejorar la interacción entre los estudiantes y la administración. Nuestro objetivo es ofrecer una plataforma eficiente y segura que integre autenticación robusta y funciones interactivas.

## Registro y Autenticación de Usuarios

### Funcionalidades de Autenticación

#### Múltiples Opciones de Inicio de Sesión
- **Registro Directo y Social**: Los usuarios pueden registrarse e iniciar sesión usando su correo electrónico tradicional o mediante plataformas como Google, Apple y Facebook para simplificar el acceso.
- **Compleción de Perfil**: Tras el registro, los usuarios deben completar su perfil, que incluye:
  - Nombre y apellido.
  - RUT, único para cada usuario.
  - Correo electrónico.
  - Relación con la universidad (categorías como estudiante, funcionario, etc.).
  - Especialidad o carrera (campo opcional, para análisis interno).

### Perfil de Usuario
- **Gestión de Información**: Los usuarios pueden actualizar su información de perfil excepto nombre, apellido y RUT que solo pueden ser modificados por administradores.
- **Acceso a Contratos y Certificados**: Visualización y acceso a contratos activos, históricos y certificados de participación en eventos de IEEE.

## Gestión de Casilleros

### Visualización y Reserva de Casilleros
- **Consulta de Disponibilidad**: Los casilleros se presentan en una interfaz interactiva, mostrando los disponibles y ocupados en tiempo real.
- **Proceso de Reserva**: Selección de casilleros seguida por la elección del período de arrendamiento (semestral o anual).

### Contratos y Pagos
- **Automatización de Contratos**: Generación dinámica de contratos en LaTeX, pre-rellenados con datos del usuario y detalles del casillero.
- **Modalidades de Pago**: Incluye opciones de transferencia bancaria, efectivo y, potencialmente, pago directo a través de integración con plataformas de pago.
- **Verificación de Pagos**: Administración recibe notificaciones para validar los pagos antes de formalizar el arriendo.

## Participación en Actividades IEEE

- **Registro en Eventos**: Inscripción a través de la plataforma para talleres, charlas y otros eventos, incluyendo la opción de recibir actualizaciones por correo electrónico.
- **Roles de Voluntariado y Membresía**: Oportunidades para unirse como voluntario o miembro activo, incluyendo la necesidad de ingresar un número de membresía para los miembros oficiales.

## Comunicación y Soporte

- **Contacto Directo**: Interfaz para usuarios registrados para enviar consultas directamente, lo que facilita la resolución rápida de problemas o preguntas.
- **Formulario de Contacto General**: Para no usuarios que necesiten comunicarse con la administración.

## Detalles Técnicos

### Arquitectura del Sistema
- **Frontend**: Implementado con HTML5, CSS3, y JavaScript.
- **Backend**: Desarrollado con Django, maneja la lógica del servidor, autenticación y base de datos.
- **Base de Datos**: Utiliza PostgreSQL para gestionar todos los datos operativos y de usuarios.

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

