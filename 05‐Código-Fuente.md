<h1>Código Fuente</h1>
<hr>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;background:#f6f8fa;">
  <p style="margin:0;line-height:1.6;">
    Esta sección documenta las partes más importantes del código del proyecto <strong>MegaSantiago</strong>.
    Se muestran fragmentos reales y representativos para comprender rápidamente el flujo, la arquitectura y los módulos.
  </p>
</section>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h2 style="margin-top:0;">Estructura del Repositorio</h2>

  <pre style="background:#f6f8fa;border:1px solid #d0d7de;border-radius:8px;padding:12px;overflow:auto;margin:12px 0 0 0;">
MegaSantiagoFront/
├── .htaccess
├── index.php
├── Controller/
│   ├── _helpers/
│   ├── AuthController.php
│   ├── CheckoutController.php
│   ├── MisPedidosController.php
│   ├── paypalController.php
│   └── productosController.php
├── Model/
│   ├── Config/ (base.php, credenciales.php, paypal_credentials.php)
│   ├── DB/ (DBConnection.php, db.php)
│   ├── DAO/ (ProductoDAO.php, BusquedaDAO.php, ...)
│   ├── Entity/ (Producto.php, ...)
│   ├── Factory/ (BaseServiceFactory.php, AuthServiceFactory.php, ProductoServiceFactory.php, ...)
│   └── Service/ (AuthService.php, ProductoService.php, PayPalService.php, ...)
└── View/
    ├── pages/
    ├── admin/
    ├── layouts/
    └── assets/
  </pre>
</section>

<hr>

<h2>1) Entrada Única y Ruteo (Front Controller)</h2>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h3 style="margin-top:0;">.htaccess</h3>
  <p style="margin:0 0 10px 0;line-height:1.6;">
    Redirige todas las rutas al <strong>index.php</strong> para centralizar el control del enrutamiento.
    Esto permite URLs limpias y un solo punto de entrada.
  </p>

  <p style="margin:0 0 10px 0;"><strong>Archivo:</strong> <code>.htaccess</code></p>

  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>RewriteEngine On
RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^ index.php [L]</code></pre>
</section>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h3 style="margin-top:0;">index.php</h3>
  <p style="margin:0 0 10px 0;line-height:1.6;">
    Define el mapeo de rutas públicas y del panel, y ejecuta el controlador correspondiente.
  </p>

  <p style="margin:0 0 10px 0;"><strong>Archivo:</strong> <code>index.php</code></p>

  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>// Rutas públicas (HTML)
$publicMap = [
  'login' =&gt; 'login.html',
  'registro' =&gt; 'registro_empresa.html',
  'recuperar-clave' =&gt; 'recuperar_clave.html',
  'carrito' =&gt; 'carrito.html',
  'mis-pedidos' =&gt; 'mis_pedidos.html',
  'buscar' =&gt; 'busqueda.html',
  'producto' =&gt; 'producto.html',
];

// Panel (ejemplos de dispatch)
if ($lower === 'dashboard') { (new DashboardController())-&gt;index(); }
if (str_starts_with($lower, 'panel/productos')) { (new ProductosController())-&gt;index(); }</code></pre>

  <p style="margin:12px 0 0 0;line-height:1.6;">
    También se mantiene compatibilidad redirigiendo rutas antiguas <code>/admin/*</code> hacia <code>/panel/*</code>.
  </p>
</section>

<hr>

<h2>2) Base URL Dinámica (rutas correctas en local y hosting)</h2>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <p style="margin:0 0 10px 0;line-height:1.6;">
    Se calcula <code>PROJECT_BASE</code> para que los enlaces funcionen correctamente aunque el proyecto esté dentro de una subcarpeta.
  </p>
  <p style="margin:0 0 10px 0;"><strong>Archivo:</strong> <code>Model/Config/base.php</code></p>

  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>function project_base_url(): string {
  $script = $_SERVER['SCRIPT_NAME'] ?? '';
  foreach (['/panel/', '/view/', '/controller/', '/model/'] as $seg) {
    $pos = strpos(strtolower($script), $seg);
    if ($pos !== false) return rtrim(substr($script, 0, $pos), '/');
  }
  $dir = rtrim(str_replace('\\', '/', dirname($script)), '/');
  return $dir === '/' ? '' : $dir;
}

define('PROJECT_BASE', project_base_url());</code></pre>
</section>

<hr>

<h2>3) Conexión a Base de Datos (PDO + Singleton)</h2>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <p style="margin:0 0 10px 0;line-height:1.6;">
    Se utiliza un Singleton para reutilizar la conexión PDO y evitar crear múltiples conexiones por request.
  </p>

  <p style="margin:0 0 10px 0;"><strong>Archivo:</strong> <code>Model/DB/DBConnection.php</code></p>

  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>class DBConnection
{
  private static $instance = null;

  public static function getInstance()
  {
    if (self::$instance instanceof PDO) return self::$instance;

    require __DIR__ . '/../Config/credenciales.php';
    $dsn = "mysql:host={$host};port={$port};dbname={$dbname};charset=utf8mb4";

    self::$instance = new PDO($dsn, $user, $pass, [
      PDO::ATTR_ERRMODE =&gt; PDO::ERRMODE_EXCEPTION,
      PDO::ATTR_DEFAULT_FETCH_MODE =&gt; PDO::FETCH_ASSOC,
      PDO::ATTR_EMULATE_PREPARES =&gt; false,
    ]);

    return self::$instance;
  }
}</code></pre>

  <p style="margin:12px 0 10px 0;"><strong>Wrapper compatible:</strong> <code>Model/DB/db.php</code></p>
  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>require_once __DIR__ . '/DBConnection.php';
function obtenerConexion() { return DBConnection::getInstance(); }</code></pre>
</section>

<hr>

<h2>4) Autenticación (Registro y Login)</h2>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <p style="margin:0 0 10px 0;line-height:1.6;">
    El controlador de autenticación recibe JSON del frontend, ejecuta la lógica en <strong>AuthService</strong> y responde como API.
  </p>

  <p style="margin:0 0 10px 0;"><strong>Archivo:</strong> <code>Controller/AuthController.php</code></p>

  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>$pdo = obtenerConexion();
$service = (new AuthServiceFactory())-&gt;create($pdo);

$accion = $_GET["accion"] ?? "";

// Body JSON
$raw = file_get_contents("php://input");
$data = json_decode($raw, true);
$data = is_array($data) ? $data : [];

$routes = [
  "registrar" =&gt; function () use ($service, $data) {
    $res = $service-&gt;registrarCliente(
      trim($data["nombre"] ?? ""),
      trim($data["apellido"] ?? ""),
      trim($data["email"] ?? ""),
      trim($data["clave"] ?? "")
    );
    api_responder($res, isset($res["error"]) ? 400 : 200);
  },

  "login" =&gt; function () use ($service, $data) {
    $res = $service-&gt;login(trim($data["email"] ?? ""), trim($data["clave"] ?? ""));
    api_responder($res, isset($res["error"]) ? 401 : 200);
  },
];</code></pre>

  <p style="margin:12px 0 0 0;line-height:1.6;">
    El <strong>AuthService</strong> se crea mediante Factory (inyección de DAO), para mantener desacoplamiento.
  </p>

  <p style="margin:10px 0 10px 0;"><strong>Archivos:</strong> <code>Model/Factory/BaseServiceFactory.php</code> y <code>Model/Factory/AuthServiceFactory.php</code></p>

  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>abstract class BaseServiceFactory implements ServiceFactory {
  final public function create(PDO $pdo): object {
    return $this-&gt;factoryMethod($pdo);
  }
  abstract protected function factoryMethod(PDO $pdo): object;
}

class AuthServiceFactory extends BaseServiceFactory {
  protected function factoryMethod(PDO $pdo): object {
    $usuarioDAO = new UsuarioDAO($pdo);
    $empresaDAO = new EmpresaDAO($pdo);
    $empresaUsuarioDAO = new EmpresaUsuarioDAO($pdo);

    return new AuthService($pdo, $usuarioDAO, $empresaDAO, $empresaUsuarioDAO);
  }
}</code></pre>
</section>

<hr>

<h2>5) Productos (Listado, Búsqueda, Detalle y Relacionados)</h2>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <p style="margin:0 0 10px 0;line-height:1.6;">
    El endpoint público de productos actúa como API (JSON) para el frontend, soportando:
    listar por categoría, buscar, ofertas, promociones, detalle, y productos relacionados.
  </p>

  <p style="margin:0 0 10px 0;"><strong>Archivo:</strong> <code>Controller/productosController.php</code></p>

  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>$pdo = obtenerConexion();
$service = (new ProductoServiceFactory())-&gt;create($pdo);

$routes = [
  "buscar" =&gt; function () use ($service) {
    $termino = trim($_GET["q"] ?? "");
    $res = $service-&gt;buscar($termino, null); // idUsuario opcional
    api_responder($res, isset($res["error"]) ? 400 : 200);
  },

  "detalle" =&gt; function () use ($service) {
    $id = (int)($_GET["id"] ?? 0);
    $res = $service-&gt;detalle($id);
    api_responder($res, isset($res["error"]) ? 404 : 200);
  },

  "relacionados" =&gt; function () use ($service) {
    $id = (int)($_GET["id"] ?? 0);
    $limit = (int)($_GET["limit"] ?? 4);
    $res = $service-&gt;relacionados($id, $limit);
    api_responder($res, isset($res["error"]) ? 400 : 200);
  },
];</code></pre>

  <p style="margin:12px 0 10px 0;"><strong>Servicio:</strong> <code>Model/Service/ProductoService.php</code></p>
  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>public function buscar(string $termino, ?int $idUsuario = null): array
{
  $termino = trim($termino);
  if ($termino === "") return ["error" =&gt; "Falta parámetro q"];

  $productos = $this-&gt;productoDAO-&gt;buscarPorNombre($termino);

  try {
    $this-&gt;busquedaDAO-&gt;registrar($termino, $idUsuario, count($productos));
  } catch (Throwable $e) {
    // si falla historial, no rompe la búsqueda
  }

  return $this-&gt;mapProductoRows($productos);
}</code></pre>

  <p style="margin:12px 0 10px 0;"><strong>DAO:</strong> <code>Model/DAO/ProductoDAO.php</code></p>
  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>public function buscarPorNombre(string $termino): array
{
  $sql = "
    SELECT p.id_producto AS id, p.nombre, p.descripcion_corta, p.precio, p.precio_oferta,
           c.slug AS categoria,
           (SELECT url_imagen FROM producto_imagenes i
             WHERE i.id_producto = p.id_producto
             ORDER BY i.es_principal DESC, i.orden ASC, i.id_imagen ASC
             LIMIT 1) AS imagen
    FROM productos p
    JOIN categorias c ON c.id_categoria = p.id_categoria
    WHERE p.activo = 1 AND p.nombre LIKE :busq
    ORDER BY p.nombre
  ";
  $stmt = $this-&gt;pdo-&gt;prepare($sql);
  $stmt-&gt;execute([":busq" =&gt; "%{$termino}%"]);
  return $stmt-&gt;fetchAll(PDO::FETCH_ASSOC);
}</code></pre>
</section>

<hr>

<h2>6) Checkout y Validación de Stock por Sucursal</h2>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <p style="margin:0 0 10px 0;line-height:1.6;">
    Este módulo entrega datos necesarios para el checkout (sucursales y direcciones) y valida stock de forma estricta:
    retiro local contra sucursal elegida, y envío seleccionando la sucursal origen que mejor cubre el carrito.
  </p>

  <p style="margin:0 0 10px 0;"><strong>Archivo:</strong> <code>Controller/CheckoutController.php</code></p>

  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>// 1) data: sucursales y direcciones
if ($accion === "data") {
  $dao = new SucursalDAO($pdo);
  $sucursales = $dao-&gt;listarActivas();

  api_responder([
    "ok" =&gt; true,
    "sucursales" =&gt; $outSuc,
    "direcciones" =&gt; $direcciones
  ], 200);
}

// 2) validar-stock: estricto por sucursal
if ($accion === "validar-stock") {
  if ($tipoEntrega === "retiro_local") {
    $falt = $faltantesEn($idSucursalRetiro);
    if (!empty($falt)) api_responder(["ok"=&gt;false,"error"=&gt;"Sobrepasa lo que hay existencia","faltantes"=&gt;$falt], 409);
    api_responder(["ok"=&gt;true,"id_sucursal_retiro"=&gt;$idSucursalRetiro], 200);
  }

  // envio: elegir sucursal que cubre todo y tiene mayor stock
  api_responder(["ok"=&gt;true, "id_sucursal_origen"=&gt;$mejor], 200);
}</code></pre>
</section>

<hr>

<h2>7) PayPal (Config pública, Crear Orden y Capturar)</h2>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <p style="margin:0 0 10px 0;line-height:1.6;">
    El flujo PayPal se separa en endpoints: configuración pública para el frontend, creación de orden, y captura.
    Incluye normalización de montos y fallbacks por sesión cuando el hosting no envía body.
  </p>

  <p style="margin:0 0 10px 0;"><strong>Archivo:</strong> <code>Controller/paypalController.php</code></p>

  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>// config público (sin BD)
if ($accion === "config") {
  ob_clean();
  api_responder(paypal_public_config_no_db(), 200);
  exit;
}

// create-order (sin BD) + normaliza monto
if ($accion === "create-order") {
  $data = json_decode(file_get_contents("php://input"), true) ?: [];

  if (session_status() !== PHP_SESSION_ACTIVE) { session_start(); }
  if (isset($data["cart"])) $_SESSION["paypal_cart"] = $data["cart"];

  $rawAmount = $data["amount"] ?? null;
  $amount = normalizarAmount($rawAmount);

  if ($amount === null) {
    ob_clean();
    api_responder(["error" =&gt; "Monto inválido (amount)"], 400);
    exit;
  }

  // token + create order en PayPal...
  ob_clean();
  api_responder(["id" =&gt; $orderJson["id"]], 200);
  exit;
}</code></pre>

  <p style="margin:12px 0 10px 0;"><strong>Servicio PayPal:</strong> <code>Model/Service/PayPalService.php</code></p>
  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>public function createOrderFromCart(array $cartItems): array
{
  $total = $this-&gt;calcularTotalDesdeBD($cartItems);
  if ($total &lt;= 0) return ["error" =&gt; "El carrito está vacío o el total es inválido."];

  $accessToken = $this-&gt;getAccessToken();
  if (isset($accessToken["error"])) return $accessToken;

  $payload = [
    "intent" =&gt; "CAPTURE",
    "purchase_units" =&gt; [[
      "amount" =&gt; [
        "currency_code" =&gt; $this-&gt;currency,
        "value" =&gt; number_format($total, 2, ".", "")
      ]
    ]]
  ];

  $res = $this-&gt;curlJson("POST", $this-&gt;baseUrl . "/v2/checkout/orders", $accessToken["access_token"], $payload);
  if (!isset($res["id"])) return ["error" =&gt; "No se pudo crear la orden en PayPal.", "detalle" =&gt; $res];
  return ["id" =&gt; $res["id"]];
}</code></pre>
</section>

<hr>

<h2>8) Mis Pedidos (solo pedidos del usuario autenticado)</h2>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <p style="margin:0 0 10px 0;line-height:1.6;">
    Este endpoint asegura que un usuario autenticado pueda ver únicamente sus pedidos y sus detalles.
    Valida sesión, verifica pertenencia del pedido y reutiliza el detalle enriquecido del panel.
  </p>

  <p style="margin:0 0 10px 0;"><strong>Archivo:</strong> <code>Controller/MisPedidosController.php</code></p>

  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>function require_login(): array
{
  $idUsuario = isset($_SESSION['id']) ? (int)$_SESSION['id'] : 0;
  $email = isset($_SESSION['email']) ? (string)$_SESSION['email'] : '';

  if ($idUsuario &lt;= 0 || $email === '') {
    api_responder(["ok" =&gt; false, "error" =&gt; "No autorizado"], 403);
  }
  return ["id" =&gt; $idUsuario, "email" =&gt; $email];
}

// listar pedidos del usuario
'listar' =&gt; function () use ($pedidoDAO) {
  $u = require_login();
  $pedidos = $pedidoDAO-&gt;listarPorUsuario((int)$u['id']);
  api_responder(["ok" =&gt; true, "pedidos" =&gt; $pedidos], 200);
},

// ver detalle del pedido (verifica pertenencia)
'ver' =&gt; function () use ($pedidoDAO, $adminPedidoDAO) {
  $u = require_login();
  $id = (int)($_GET['id'] ?? 0);

  $pedidoBase = $pedidoDAO-&gt;obtenerPorIdYUsuario($id, (int)$u['id']);
  if (!$pedidoBase) api_responder(["ok" =&gt; false, "error" =&gt; "Pedido no encontrado"], 404);

  $pedido = $adminPedidoDAO-&gt;obtener($id);
  $detalle = $adminPedidoDAO-&gt;detalle($id);

  api_responder(["ok" =&gt; true, "pedido" =&gt; ["id_pedido" =&gt; $id, "items" =&gt; $detalle]], 200);
},</code></pre>
</section>

<hr>

<h2>9) Panel Admin (ejemplo de vista y render)</h2>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <p style="margin:0 0 10px 0;line-height:1.6;">
    Las vistas del panel se encuentran en <code>View/admin</code>. Se utiliza Bootstrap para estructura visual.
    El siguiente fragmento muestra cómo se renderiza el buscador y una tabla de productos en el panel.
  </p>

  <p style="margin:0 0 10px 0;"><strong>Archivo:</strong> <code>View/admin/productos/index.view.php</code></p>

  <p style="margin:0 0 10px 0;line-height:1.6;color:#57606a;">
    Nota: el fragmento está escapado para que se vea en la Wiki.
  </p>

  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>&lt;form method="GET" class="d-flex w-50"&gt;
  &lt;input
    type="text"
    name="q"
    class="form-control me-2"
    placeholder="Buscar por nombre o SKU..."
    value="&lt;?= htmlspecialchars($_GET['q'] ?? '') ?&gt;"&gt;
  &lt;button class="btn btn-outline-primary"&gt;Buscar&lt;/button&gt;
&lt;/form&gt;

&lt;?php foreach ($productos as $p): ?&gt;
  &lt;tr&gt;
    &lt;td&gt;&lt;?= htmlspecialchars($p["nombre"]) ?&gt;&lt;/td&gt;
    &lt;td&gt;$&lt;?= number_format($p["precio"], 2) ?&gt;&lt;/td&gt;
  &lt;/tr&gt;
&lt;?php endforeach; ?&gt;</code></pre>
</section>

<hr>

<h2>Módulos adicionales (fragmentos explicativos por módulo)</h2>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;background:#f6f8fa;">
  <p style="margin:0;line-height:1.6;">
    Puedes ampliar esta página agregando subsecciones por cada módulo adicional:
    recuperación de contraseña, gestión de imágenes, inventario por sucursal, reportes, etc.
  </p>
</section>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h3 style="margin-top:0;">1) Recuperación de contraseña</h3>

  <p style="margin:0 0 10px 0;line-height:1.6;">
    Este módulo permite solicitar un enlace o código de recuperación, validar el token y establecer una nueva contraseña.
    Se recomienda separar claramente: <strong>solicitar</strong> (enviar correo), <strong>validar token</strong> y <strong>resetear</strong>.
  </p>

  <table style="width:100%; border-collapse:collapse; margin-top:12px;">
    <thead>
      <tr style="background:#f6f8fa;">
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Componente</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Archivos sugeridos</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Responsabilidad</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><strong>Controller</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px;">
          <code>Controller/AuthController.php</code> (acciones recuperar/reset) o <code>Controller/RecuperacionController.php</code>
        </td>
        <td style="border:1px solid #d0d7de; padding:8px;">Recibe request, valida entrada, llama a Service y responde JSON.</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><strong>Service</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/Service/AuthService.php</code> o <code>Model/Service/RecuperacionService.php</code></td>
        <td style="border:1px solid #d0d7de; padding:8px;">Genera token, maneja expiración, dispara envío de correo, resetea clave.</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><strong>DAO</strong></td>
        <td style="border:1 solid #d0d7de; padding:8px;"><code>Model/DAO/UsuarioDAO.php</code> + <code>Model/DAO/PasswordResetDAO.php</code></td>
        <td style="border:1px solid #d0d7de; padding:8px;">Persistir token, buscar usuario, actualizar hash de contraseña.</td>
      </tr>
    </tbody>
  </table>

  <h4 style="margin:14px 0 8px 0;">Fragmento: flujo de solicitud (ejemplo)</h4>
  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>// Controller (acción: solicitar-recuperacion)
$email = trim($data["email"] ?? "");
if ($email === "") api_responder(["error" =&gt; "Email requerido"], 400);

$res = $service-&gt;solicitarRecuperacion($email);
api_responder($res, isset($res["error"]) ? 400 : 200);</code></pre>
</section>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h3 style="margin-top:0;">2) Gestión de imágenes de productos</h3>

  <p style="margin:0 0 10px 0;line-height:1.6;">
    Este módulo permite subir, validar, almacenar y asociar imágenes a productos. Debe incluir validaciones:
    tipo MIME, tamaño máximo, nombre seguro y ruta final. Si usas hosting, considerar permisos y rutas absolutas.
  </p>

  <table style="width:100%; border-collapse:collapse; margin-top:12px;">
    <thead>
      <tr style="background:#f6f8fa;">
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Componente</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Archivos sugeridos</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Responsabilidad</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><strong>Controller</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>Controller/Admin/ProductosController.php</code> (acciones subir/eliminar)</td>
        <td style="border:1px solid #d0d7de; padding:8px;">Procesa <code>$_FILES</code>, delega a Service y responde estado.</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><strong>Service</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/Service/Admin/AdminProductoService.php</code> o <code>ImagenService.php</code></td>
        <td style="border:1px solid #d0d7de; padding:8px;">Valida imagen, mueve archivo, arma URL final, actualiza BD.</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><strong>DAO</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/DAO/ProductoImagenDAO.php</code></td>
        <td style="border:1px solid #d0d7de; padding:8px;">Inserta/actualiza registro de imagen y marca principal/orden.</td>
      </tr>
    </tbody>
  </table>

  <h4 style="margin:14px 0 8px 0;">Fragmento: validación + guardado (plantilla)</h4>
  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>// Service: validar y mover imagen
if (!isset($_FILES["imagen"]) || $_FILES["imagen"]["error"] !== UPLOAD_ERR_OK) {
  throw new Exception("No se recibió imagen válida.");
}

$tmp  = $_FILES["imagen"]["tmp_name"];
$mime = mime_content_type($tmp);
$ok   = in_array($mime, ["image/jpeg","image/png","image/webp"], true);
if (!$ok) throw new Exception("Formato de imagen no permitido.");

$destDir = __DIR__ . "/../../View/assets/img/productos";
if (!is_dir($destDir)) mkdir($destDir, 0775, true);

$nombreSeguro = "prod_" . $idProducto . "_" . time() . ".jpg";
$destPath = $destDir . "/" . $nombreSeguro;

if (!move_uploaded_file($tmp, $destPath)) throw new Exception("No se pudo guardar la imagen.");</code></pre>
</section>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h3 style="margin-top:0;">3) Inventario por sucursal</h3>

  <p style="margin:0 0 10px 0;line-height:1.6;">
    Este módulo controla stock por sucursal y se utiliza especialmente en el checkout para validar si el carrito
    puede ser atendido por una sucursal específica (retiro) o seleccionar la mejor sucursal (envío).
  </p>

  <table style="width:100%; border-collapse:collapse; margin-top:12px;">
    <thead>
      <tr style="background:#f6f8fa;">
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Componente</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Archivos sugeridos</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Responsabilidad</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><strong>Controller</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>Controller/CheckoutController.php</code> (acción validar-stock)</td>
        <td style="border:1px solid #d0d7de; padding:8px;">Valida stock antes de permitir pago y define sucursal origen/destino.</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><strong>DAO</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/DAO/InventarioSucursalDAO.php</code></td>
        <td style="border:1px solid #d0d7de; padding:8px;">Consulta stock por producto y sucursal; faltantes por carrito.</td>
      </tr>
    </tbody>
  </table>

  <h4 style="margin:14px 0 8px 0;">Fragmento: faltantes por sucursal (plantilla)</h4>
  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>// DAO: verifica stock de una lista de items para una sucursal
$sql = "SELECT stock FROM inventario_sucursal WHERE id_sucursal = :s AND id_producto = :p LIMIT 1";
$stmt = $pdo-&gt;prepare($sql);

$faltantes = [];
foreach ($items as $it) {
  $stmt-&gt;execute([":s" =&gt; $idSucursal, ":p" =&gt; (int)$it["id_producto"]]);
  $row = $stmt-&gt;fetch(PDO::FETCH_ASSOC);
  $stock = (int)($row["stock"] ?? 0);
  if ($stock &lt; (int)$it["cantidad"]) {
    $faltantes[] = ["id_producto" =&gt; (int)$it["id_producto"], "necesita" =&gt; (int)$it["cantidad"], "stock" =&gt; $stock];
  }
}
return $faltantes;</code></pre>
</section>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h3 style="margin-top:0;">4) Reportes</h3>

  <p style="margin:0 0 10px 0;line-height:1.6;">
    Los reportes permiten visualizar información consolidada para toma de decisiones (ventas, pedidos, productos, inventario).
    Normalmente incluyen filtros por fecha, estado y sucursal.
  </p>

  <table style="width:100%; border-collapse:collapse; margin-top:12px;">
    <thead>
      <tr style="background:#f6f8fa;">
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Componente</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Archivos sugeridos</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Responsabilidad</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><strong>Controller</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>Controller/Admin/ReportesController.php</code> (o equivalente)</td>
        <td style="border:1px solid #d0d7de; padding:8px;">Recibe filtros, llama a DAO y entrega resultados a la vista.</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><strong>DAO</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/DAO/ReporteDAO.php</code></td>
        <td style="border:1px solid #d0d7de; padding:8px;">Consultas agregadas (SUM, COUNT, GROUP BY).</td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px;"><strong>Vista</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px;"><code>View/admin/reportes/index.view.php</code></td>
        <td style="border:1px solid #d0d7de; padding:8px;">Tablas, filtros y exportación (si aplica).</td>
      </tr>
    </tbody>
  </table>

  <h4 style="margin:14px 0 8px 0;">Fragmento: reporte de ventas por rango (plantilla)</h4>
  <pre style="background:#0b1020;color:#e6edf3;border-radius:8px;padding:12px;overflow:auto;border:1px solid #d0d7de;"><code>// DAO: ventas por rango de fechas
$sql = "SELECT DATE(v.fecha) AS dia,
               COUNT(*) AS ventas,
               SUM(v.total) AS total
        FROM ventas v
        WHERE v.fecha BETWEEN :ini AND :fin
        GROUP BY DATE(v.fecha)
        ORDER BY dia ASC";

$stmt = $pdo-&gt;prepare($sql);
$stmt-&gt;execute([":ini" =&gt; $desde, ":fin" =&gt; $hasta]);
return $stmt-&gt;fetchAll(PDO::FETCH_ASSOC) ?: [];</code></pre>
</section>
