# Checklist de Renovación de Equipos

Herramienta web para que el **técnico de soporte en terreno** registre y documente, paso a paso, el **reemplazo de un equipo computacional**: datos del usuario, equipo retirado, equipo instalado, checklist de configuración y cierre con firma. Al final genera un **informe imprimible o en PDF** para entregar al cliente.

Funciona en un solo archivo HTML, sin instalación ni servidor.

![Checklist de Renovación de Equipos](screenshot.jpg)

## Funcionalidades

- **Datos generales de la intervención**: fecha, técnico responsable, contacto, sucursal y dirección.
- **Datos del usuario**: nombre, correo corporativo e ID de dominio.
- **Equipo retirado y equipo instalado**: host, IP, marca/modelo, número de serie, activo fijo, sistema operativo y estado.
- **Checklist del procedimiento**: configuración, red y dominio, Outlook, impresoras, software y validaciones finales.
- **Observaciones y firma** de conformidad.
- **Barra de progreso** por sección y general.
- **Informe final** listo para imprimir o guardar como PDF.
- **Gestión de usuarios** con roles de Administrador y Técnico.

## Cómo usarla

1. Descarga `index.html` y ábrelo en Chrome, Edge o Firefox.
2. La primera vez, crea el **usuario administrador** (contraseña de mínimo 8 caracteres).
3. Desde ⚙ Usuarios, el administrador puede crear cuentas para los técnicos.
4. Completa cada sección y presiona **Generar informe**.

## Seguridad

- No incluye usuarios ni contraseñas por defecto.
- Las contraseñas se guardan cifradas (**PBKDF2-SHA256 con sal aleatoria**), solo en el navegador donde se crean.
- Al ser una app 100 % local, el inicio de sesión es una **barrera de privacidad local**, no una autenticación de servidor.

## Tecnologías

HTML5, CSS3 y JavaScript sin frameworks, con la Web Crypto API y localStorage.

## Autor

**Eduardo López**, Especialista Senior en Soporte TI, con más de 15 años de experiencia en soporte N1/N2/N3, rollouts y renovación tecnológica.
