<h1>Código Fuente</h1>

<hr>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0; background:#f6f8fa;">
  <p style="margin:0; line-height:1.6;">
    En esta sección se documenta la organización del código fuente del proyecto MegaSantiago, las rutas principales,
    la forma de ejecución en entorno local y los módulos más relevantes del sistema.
  </p>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Repositorio</h2>
  <p style="margin:0; line-height:1.6;">
    El código fuente se encuentra versionado en GitHub. Se recomienda mantener una rama principal estable (main/master)
    y ramas por funcionalidad para integrar cambios mediante pull requests.
  </p>

  <ul style="margin:12px 0 0 0; padding-left:18px; line-height:1.8;">
    <li><strong>Repositorio Front:</strong> <code>MegaSantiagoFront</code></li>
    <li><strong>Wiki:</strong> Documentación técnica del proyecto</li>
  </ul>

  <p style="margin:12px 0 0 0; line-height:1.6; color:#57606a;">
    Reemplaza los enlaces a continuación con tus links reales del repositorio.
  </p>

  <ul style="margin:12px 0 0 0; padding-left:18px; line-height:1.8;">
    <li><a href="PON_AQUI_LINK_DEL_REPO" target="_blank">Ver repositorio</a></li>
    <li><a href="PON_AQUI_LINK_DEL_REPO/tree/main" target="_blank">Ver estructura (main)</a></li>
  </ul>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Estructura del Código</h2>
  <p style="margin:0; line-height:1.6;">
    El proyecto está organizado por capas siguiendo MVC y capas de soporte (DAO, Service, Entity, Factory).
  </p>

  <pre style="background:#f6f8fa; border:1px solid #d0d7de; border-radius:8px; padding:12px; margin-top:12px; overflow:auto;">
MegaSantiagoFront/
├── .htaccess
├── index.php
├── Controller/
│   ├── Admin/
│   ├── Api/
│   └── _helpers/
├── Model/
│   ├── Config/
│   ├── DB/
│   ├── DAO/
│   ├── Entity/
│   ├── Service/
│   └── Factory/
└── View/
    ├── pages/
    ├── admin/
    ├── layouts/
    └── assets/
  </pre>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Archivos Clave</h2>

  <table style="width:100%; border-collapse:collapse; margin-top:12px;">
    <thead>
      <tr style="background:#f6f8fa;">
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Archivo</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Rol</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>.htaccess</code></td>
        <td style="border:1px solid #d0d7de; padding:8px;">Reescritura de rutas para que todo pase por <code>index.php</code></td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>index.php</code></td>
        <td style="border:1px solid #d0d7de; padding:8px;">Front Controller: enrutamiento y carga de vistas/controladores</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/Config/base.php</code></td>
        <td style="border:1px solid #d0d7de; padding:8px;">Define <code>PROJECT_BASE</code> para rutas correctas en local/hosting</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/DB/DBConnection.php</code></td>
        <td style="border:1px solid #d0d7de; padding:8px;">Singleton PDO: conexión única a la base de datos</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/Service/*</code></td>
        <td style="border:1px solid #d0d7de; padding:8px;">Reglas de negocio, transacciones y procesos principales</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/DAO/*</code></td>
        <td style="border:1px solid #d0d7de; padding:8px;">Consultas SQL y acceso a datos (prepared statements)</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>View/</code></td>
        <td style="border:1px solid #d0d7de; padding:8px;">Vistas públicas y del panel, recursos CSS/JS</td>
      </tr>
    </tbody>
  </table>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Ejecución en Local (XAMPP)</h2>
  <ol style="margin:0; padding-left:18px; line-height:1.8;">
    <li>Copiar el proyecto dentro de <code>htdocs</code> (por ejemplo: <code>C:\xampp\htdocs\MegaSantiagoFront</code>).</li>
    <li>Configurar la base de datos en MySQL y actualizar <code>Model/Config/credenciales.php</code>.</li>
    <li>Iniciar Apache y MySQL desde el panel de XAMPP.</li>
    <li>Abrir en el navegador: <code>http://localhost/MegaSantiagoFront/</code>.</li>
  </ol>

  <p style="margin:12px 0 0 0; line-height:1.6; color:#57606a;">
    Si el proyecto está dentro de una subcarpeta, <code>PROJECT_BASE</code> se encarga de construir rutas correctas.
  </p>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Convenciones del Código</h2>
  <ul style="margin:0; padding-left:18px; line-height:1.8;">
    <li>Controladores no deben contener SQL directo; solo orquestan y llaman a Services.</li>
    <li>Services contienen validaciones y transacciones (<code>beginTransaction</code>, <code>commit</code>, <code>rollBack</code>).</li>
    <li>DAO contiene SQL con <code>prepare</code> y <code>execute</code>.</li>
    <li>Entities representan objetos del dominio y mapean datos provenientes de DAO.</li>
    <li>Factories crean servicios inyectando dependencias.</li>
  </ul>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Ejemplos de Código (módulos clave)</h2>

  <h3 style="margin-bottom:8px;">Ejemplo 1: Front Controller (index.php)</h3>
  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
// Entrada única del sistema (Front Controller)
// Define rutas públicas y panel, luego invoca controlador o vista según la URL.
  </code></pre>

  <h3 style="margin-bottom:8px; margin-top:14px;">Ejemplo 2: Service (transacción)</h3>
  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
$this-&gt;pdo-&gt;beginTransaction();
try {
  // operaciones DAO
  $this-&gt;pdo-&gt;commit();
} catch (Exception $e) {
  $this-&gt;pdo-&gt;rollBack();
  throw $e;
}
  </code></pre>

  <h3 style="margin-bottom:8px; margin-top:14px;">Ejemplo 3: DAO (prepared statement)</h3>
  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
$stmt = $pdo-&gt;prepare("SELECT * FROM productos WHERE nombre LIKE :q");
$stmt-&gt;execute([":q" =&gt; "%".$q."%"]);
$rows = $stmt-&gt;fetchAll(PDO::FETCH_ASSOC);
  </code></pre>

  <p style="margin:12px 0 0 0; line-height:1.6; color:#57606a;">
    Recomendación: No copies archivos completos en la Wiki; enlaza a los archivos en GitHub y muestra solo fragmentos clave.
  </p>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Enlaces sugeridos a módulos</h2>
  <p style="margin:0; line-height:1.6;">
    Agrega enlaces directos a carpetas o archivos importantes del repositorio:
  </p>

  <ul style="margin:12px 0 0 0; padding-left:18px; line-height:1.8;">
    <li><a href="PON_LINK_CONTROLLER" target="_blank">Controller/</a></li>
    <li><a href="PON_LINK_MODEL_SERVICE" target="_blank">Model/Service/</a></li>
    <li><a href="PON_LINK_MODEL_DAO" target="_blank">Model/DAO/</a></li>
    <li><a href="PON_LINK_VIEW" target="_blank">View/</a></li>
  </ul>
</section>
