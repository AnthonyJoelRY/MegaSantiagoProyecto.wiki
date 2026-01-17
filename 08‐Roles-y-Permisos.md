<h1>Roles y Permisos</h1>

<hr>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;background:#f6f8fa;">
  <p style="margin:0;line-height:1.6;">
    El sistema <strong>MegaSantiago</strong> implementa un control de acceso basado en roles (RBAC),
    permitiendo restringir funcionalidades según el tipo de usuario autenticado.
    Cada rol define claramente qué acciones puede realizar dentro del sistema,
    tanto en el portal público como en el panel administrativo.
  </p>
</section>

<!-- ========================= -->
<!-- DESCRIPCIÓN GENERAL -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h2 style="margin-top:0;">Modelo de Roles</h2>

  <p style="line-height:1.6;">
    El control de permisos se basa en la información almacenada en la sesión del usuario
    (por ejemplo <code>$_SESSION["rol"]</code>).  
    Antes de ejecutar acciones sensibles, los controladores validan que el usuario
    tenga un rol autorizado.
  </p>

  <ul style="margin:10px 0 0 18px;line-height:1.8;">
    <li>Los usuarios no autenticados solo acceden a vistas públicas.</li>
    <li>Los usuarios autenticados acceden a funcionalidades según su rol.</li>
    <li>Las rutas del panel están protegidas desde el controlador.</li>
  </ul>
</section>

<!-- ========================= -->
<!-- TABLA DE ROLES -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h2 style="margin-top:0;">Roles definidos en el sistema</h2>

  <table style="width:100%;border-collapse:collapse;margin-top:12px;">
    <thead>
      <tr style="background:#f6f8fa;">
        <th style="border:1px solid #d0d7de;padding:8px;text-align:left;">Rol</th>
        <th style="border:1px solid #d0d7de;padding:8px;text-align:left;">Descripción</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border:1px solid #d0d7de;padding:8px;"><strong>Administrador</strong></td>
        <td style="border:1px solid #d0d7de;padding:8px;">
          Usuario con control total del sistema. Accede al panel administrativo,
          gestión de productos, inventario, pedidos, reportes y configuración general.
        </td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de;padding:8px;"><strong>Empleado</strong></td>
        <td style="border:1px solid #d0d7de;padding:8px;">
          Usuario operativo del sistema. Accede al panel para gestionar productos,
          pedidos y tareas asignadas, pero sin permisos administrativos completos.
        </td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de;padding:8px;"><strong>Cliente</strong></td>
        <td style="border:1px solid #d0d7de;padding:8px;">
          Usuario final del sistema. Puede registrarse, iniciar sesión,
          realizar compras, gestionar direcciones y visualizar sus pedidos.
        </td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de;padding:8px;"><strong>Visitante</strong></td>
        <td style="border:1px solid #d0d7de;padding:8px;">
          Usuario no autenticado. Puede navegar por el catálogo y visualizar productos,
          pero no realizar compras ni acceder a información privada.
        </td>
      </tr>
    </tbody>
  </table>
</section>

<!-- ========================= -->
<!-- PERMISOS POR ROL -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h2 style="margin-top:0;">Permisos por rol</h2>

  <table style="width:100%;border-collapse:collapse;margin-top:12px;">
    <thead>
      <tr style="background:#f6f8fa;">
        <th style="border:1px solid #d0d7de;padding:8px;text-align:left;">Funcionalidad</th>
        <th style="border:1px solid #d0d7de;padding:8px;text-align:center;">Administrador</th>
        <th style="border:1px solid #d0d7de;padding:8px;text-align:center;">Empleado</th>
        <th style="border:1px solid #d0d7de;padding:8px;text-align:center;">Cliente</th>
        <th style="border:1px solid #d0d7de;padding:8px;text-align:center;">Visitante</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border:1px solid #d0d7de;padding:8px;">Ver catálogo de productos</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✔</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✔</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✔</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✔</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de;padding:8px;">Comprar productos</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✔</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✖</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✔</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✖</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de;padding:8px;">Ver mis pedidos</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✔</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✖</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✔</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✖</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de;padding:8px;">Gestionar productos</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✔</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✔</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✖</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✖</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de;padding:8px;">Acceder al panel administrativo</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✔</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✔</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✖</td>
        <td style="border:1px solid #d0d7de;padding:8px;text-align:center;">✖</td>
      </tr>
    </tbody>
  </table>
</section>

<!-- ========================= -->
<!-- VALIDACIÓN TÉCNICA -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h2 style="margin-top:0;">Validación técnica de permisos</h2>

  <p style="line-height:1.6;">
    La validación de roles se realiza directamente en los controladores,
    verificando la sesión antes de ejecutar acciones sensibles.
  </p>

  <p><strong>Ejemplo:</strong> protección de rutas del panel administrativo</p>

  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>
if (session_status() !== PHP_SESSION_ACTIVE) session_start();
$rol = $_SESSION["rol"] ?? 0;

if (!isset($_SESSION["usuario"]) || ($rol !== 1 && $rol !== 4)) {
  header("Location: " . PROJECT_BASE . "/index.html");
  exit;
}
  </code></pre>
</section>

<!-- ========================= -->
<!-- VISTAS POR ROL -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h2 style="margin-top:0;">Vistas del sistema según rol</h2>

  <p style="line-height:1.6;">
    A continuación se muestran ejemplos visuales del sistema para cada tipo de usuario,
    evidenciando las diferencias de acceso y funcionalidades disponibles según el rol.
  </p>
</section>

<!-- ADMINISTRADOR -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;background:#f6f8fa;">
  <h3 style="margin-top:0;">Administrador</h3>

  <p style="line-height:1.6;">
    El rol Administrador tiene acceso completo al panel administrativo,
    incluyendo gestión de productos, inventario, pedidos, reportes y configuración general.
  </p>

  <div style="text-align:center;">
    <img
      src="https://github.com/user-attachments/assets/7b785843-56d5-43d5-b7ad-3f860e43cfff"
      alt="Vista Administrador"
      style="max-width:85%;border:1px solid #d0d7de;border-radius:8px;">
  </div>
</section>

<!-- EMPRESA -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h3 style="margin-top:0;">Empresa</h3>

  <p style="line-height:1.6;">
    El rol Empresa permite administrar la información general del negocio,
    así como la gestión de productos y pedidos asociados a la empresa registrada.
  </p>

  <div style="text-align:center;">
    <img
      src="https://github.com/user-attachments/assets/272b9f97-837b-4eb6-816c-b01530ec7155"
      alt="Vista Empresa"
      style="max-width:85%;border:1px solid #d0d7de;border-radius:8px;">
  </div>
</section>

<!-- EMPLEADO -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;background:#f6f8fa;">
  <h3 style="margin-top:0;">Empleado</h3>

  <p style="line-height:1.6;">
    El rol Empleado accede al panel para realizar tareas operativas,
    como gestión de productos y pedidos, sin permisos administrativos completos.
  </p>

  <div style="text-align:center;">
    <img
      src="https://github.com/user-attachments/assets/09eb4e4a-48fe-4e92-bf79-82d79839b202"
      alt="Vista Empleado"
      style="max-width:85%;border:1px solid #d0d7de;border-radius:8px;">
  </div>
</section>

<!-- CLIENTE -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h3 style="margin-top:0;">Cliente</h3>

  <p style="line-height:1.6;">
    El rol Cliente corresponde al usuario final del sistema.
    Puede navegar por el catálogo, realizar compras, gestionar direcciones
    y consultar el estado de sus pedidos.
  </p>

  <div style="text-align:center;">
    <img
      src="https://github.com/user-attachments/assets/b90bf209-24ca-4e99-aefb-f81a0367e761"
      alt="Vista Cliente"
      style="max-width:85%;border:1px solid #d0d7de;border-radius:8px;">
  </div>
</section>



