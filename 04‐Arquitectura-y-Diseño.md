<h1>Arquitectura y Diseño</h1>

<hr>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0; background:#f6f8fa;">
  <p style="margin:0; line-height:1.6;">
    El proyecto MegaSantiago implementa una arquitectura basada en MVC (Modelo - Vista - Controlador) reforzada con un
    Front Controller (punto único de entrada), además de capas de Servicio (Service), Acceso a Datos (DAO) y Entidades (Entity).
    Esta estructura permite separar responsabilidades, mantener el código organizado y facilitar el mantenimiento y escalabilidad.
  </p>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Estructura General del Proyecto</h2>
  <p style="margin:0; line-height:1.6;">
    La organización del repositorio está alineada a la separación por capas:
  </p>

  <pre style="background:#f6f8fa; border:1px solid #d0d7de; border-radius:8px; padding:12px; margin-top:12px; overflow:auto;">
MegaSantiagoFront/
├── .htaccess
├── index.php                (Front Controller)
├── Controller/              (Controladores)
│   ├── Admin/               (Controladores del panel)
│   └── _helpers/
├── Model/
│   ├── Config/              (base.php, credenciales, etc.)
│   ├── DB/                  (DBConnection + db.php)
│   ├── DAO/                 (Acceso a datos)
│   ├── Entity/              (Entidades de dominio)
│   ├── Service/             (Reglas y procesos)
│   └── Lib/ Factory/
└── View/
    ├── pages/               (HTML público)
    ├── admin/               (Vistas del panel)
    ├── layouts/
    └── assets/              (CSS / JS / imágenes)
  </pre>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Front Controller y Enrutamiento</h2>
  <p style="margin:0; line-height:1.6;">
    El sistema utiliza un único punto de entrada (<strong>index.php</strong>) para manejar rutas públicas y del panel,
    apoyado por reglas en <strong>.htaccess</strong>. Esto permite URLs limpias y centraliza el control de navegación.
  </p>

  <h3 style="margin-bottom:8px;">.htaccess (rewrite hacia index.php)</h3>
  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^ index.php [L]
  </code></pre>

  <h3 style="margin-bottom:8px; margin-top:14px;">index.php (mapeo de rutas principales)</h3>
  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
// Rutas públicas (HTML)
$publicMap = [
  'login' => 'login.html',
  'registro' => 'registro_empresa.html',
  'recuperar-clave' => 'recuperar_clave.html',
  'carrito' => 'carrito.html',
  'mis-pedidos' => 'mis_pedidos.html',
  'buscar' => 'busqueda.html',
  'producto' => 'producto.html',
];

// Panel
if ($lower === 'dashboard') { (new DashboardController())->index(); }
if (str_starts_with($lower, 'panel/productos')) { (new ProductosController())->index(); }
  </code></pre>

  <p style="margin:12px 0 0 0; line-height:1.6;">
    Adicionalmente se mantiene compatibilidad redirigiendo rutas antiguas <strong>/admin/*</strong> hacia
    <strong>/panel/*</strong>.
  </p>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Configuración de Rutas Base</h2>
  <p style="margin:0; line-height:1.6;">
    Para asegurar que las rutas funcionen tanto en local como en hosting (y también si el proyecto está dentro de una subcarpeta),
    se calcula una constante <strong>PROJECT_BASE</strong> en <strong>Model/Config/base.php</strong>.
  </p>

  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
function project_base_url(): string {
  $script = $_SERVER['SCRIPT_NAME'] ?? '';
  foreach (['/panel/', '/view/', '/controller/', '/model/'] as $seg) {
    $pos = strpos(strtolower($script), $seg);
    if ($pos !== false) return rtrim(substr($script, 0, $pos), '/');
  }
  $dir = rtrim(str_replace('\\', '/', dirname($script)), '/');
  return $dir === '/' ? '' : $dir;
}

define('PROJECT_BASE', project_base_url());
  </code></pre>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Capa Modelo: Conexión a Base de Datos (PDO Singleton)</h2>
  <p style="margin:0; line-height:1.6;">
    La conexión a la base de datos se maneja mediante un Singleton (<strong>DBConnection</strong>) para evitar múltiples conexiones
    por request y estandarizar el uso de PDO.
  </p>

  <h3 style="margin-bottom:8px;">Model/DB/DBConnection.php</h3>
  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
class DBConnection {
  private static $instance = null;

  public static function getInstance() {
    if (self::$instance instanceof PDO) return self::$instance;

    require __DIR__ . '/../Config/credenciales.php';
    $dsn = "mysql:host={$host};port={$port};dbname={$dbname};charset=utf8mb4";

    self::$instance = new PDO($dsn, $user, $pass, [
      PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
      PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
      PDO::ATTR_EMULATE_PREPARES => false,
    ]);

    return self::$instance;
  }
}
  </code></pre>

  <h3 style="margin-bottom:8px; margin-top:14px;">Wrapper para compatibilidad: Model/DB/db.php</h3>
  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
require_once __DIR__ . '/DBConnection.php';
function obtenerConexion() { return DBConnection::getInstance(); }
  </code></pre>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Capa Controlador: Orquestación y Seguridad por Rol</h2>
  <p style="margin:0; line-height:1.6;">
    Los controladores reciben la solicitud, validan permisos (sesión/rol), invocan la capa Service y finalmente
    envían datos a la vista correspondiente.
  </p>

  <h3 style="margin-bottom:8px;">Ejemplo real: Controller/Admin/ProductosController.php</h3>
  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
private function asegurarAdminOEmpleado(): void {
  if (session_status() !== PHP_SESSION_ACTIVE) session_start();
  $rol = isset($_SESSION["rol"]) ? (int)$_SESSION["rol"] : 0;

  if (!isset($_SESSION["usuario"]) || ($rol !== 1 && $rol !== 4)) {
    header("Location: " . PROJECT_BASE . "/index.html");
    exit;
  }
}

public function index(): void {
  $this->asegurarAdminOEmpleado();

  $q = trim($_GET["q"] ?? "");
  $pdo = obtenerConexion();
  $service = new AdminProductoService($pdo);

  $productos = $service->listar($q);
  require __DIR__ . "/../../View/admin/productos/index.view.php";
}
  </code></pre>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Capa Service: Reglas de Negocio y Transacciones</h2>
  <p style="margin:0; line-height:1.6;">
    La capa Service encapsula validaciones, procesos y transacciones (begin/commit/rollback). En MegaSantiago se usa
    para centralizar lógica y evitar que el controlador contenga reglas complejas.
  </p>

  <h3 style="margin-bottom:8px;">Ejemplo real: Model/Service/Admin/AdminProductoService.php</h3>
  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
public function crear($post) {
  $idCategoria = (int)($post["id_categoria"] ?? 0);
  $nombre      = trim($post["nombre"] ?? "");
  $precio      = (float)($post["precio"] ?? 0);
  $sku         = trim($post["sku"] ?? "");

  if ($idCategoria <= 0 || $nombre === "" || $precio <= 0 || $sku === "") {
    throw new Exception("Faltan datos obligatorios del producto.");
  }

  $this->pdo->beginTransaction();
  try {
    $idProducto = $this->dao->insertarProducto([
      "id_categoria" => $idCategoria,
      "nombre" => $nombre,
      "precio" => $precio,
      "sku" => $sku,
      "stock_minimo" => (int)($post["stock_minimo"] ?? 0),
    ]);

    $this->dao->insertarInventarioConStock($idProducto, (int)($post["stock"] ?? 0));
    $this->pdo->commit();
    return $idProducto;
  } catch (Exception $e) {
    $this->pdo->rollBack();
    throw $e;
  }
}
  </code></pre>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Capa DAO: Acceso a Datos con Prepared Statements</h2>
  <p style="margin:0; line-height:1.6;">
    La capa DAO concentra el SQL y el acceso a base de datos mediante consultas preparadas. Esto reduce riesgos de inyección SQL
    y hace que las operaciones sean reutilizables.
  </p>

  <h3 style="margin-bottom:8px;">Ejemplo real: Model/DAO/Admin/AdminProductoDAO.php</h3>
  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
public function listar(?string $q = null): array {
  $sql = "SELECT p.id_producto, p.nombre, p.sku, p.precio
          FROM productos p";

  $params = [];
  if ($q !== null && trim($q) !== '') {
    $sql .= " WHERE (p.nombre LIKE :q1 OR p.sku LIKE :q2) ";
    $like = "%" . trim($q) . "%";
    $params[":q1"] = $like;
    $params[":q2"] = $like;
  }

  $stmt = $this->pdo->prepare($sql);
  $stmt->execute($params);
  return $stmt->fetchAll(PDO::FETCH_ASSOC) ?: [];
}
  </code></pre>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Capa Entity: Modelo de Dominio (Producto)</h2>
  <p style="margin:0; line-height:1.6;">
    Las entidades representan objetos del dominio y permiten mapear filas de base de datos a estructuras consistentes.
    En este proyecto la entidad <strong>Producto</strong> incluye un método <strong>fromRow</strong> para adaptarse a distintos
    resultados SQL sin romper compatibilidad.
  </p>

  <h3 style="margin-bottom:8px;">Ejemplo real: Model/Entity/Producto.php</h3>
  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
class Producto implements JsonSerializable {
  public int $id = 0;
  public string $nombre = "";
  public ?float $precio = null;
  public ?string $sku = null;

  public static function fromRow(array $row): self {
    $p = new self();
    if (isset($row["id_producto"])) $p->id = (int)$row["id_producto"];
    if (isset($row["nombre"])) $p->nombre = (string)$row["nombre"];
    if (isset($row["precio"])) $p->precio = (float)$row["precio"];
    if (isset($row["sku"])) $p->sku = (string)$row["sku"];
    return $p;
  }
}
  </code></pre>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Capa Vista: Render y Componentes</h2>
  <p style="margin:0; line-height:1.6;">
    Las vistas se organizan en páginas públicas (<strong>View/pages</strong>) y vistas del panel
    (<strong>View/admin</strong>). En el panel se utiliza Bootstrap para estructurar tablas, formularios y navegación.
  </p>

  <h3 style="margin-bottom:8px;">Ejemplo real: View/admin/productos/index.view.php</h3>

  <p style="margin:0 0 10px 0; line-height:1.6; color:#57606a;">
    Nota: el código de vista PHP se muestra escapado para que GitHub Wiki lo renderice correctamente.
  </p>

  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
&lt;form method="GET" class="d-flex w-50"&gt;
  &lt;input type="text" name="q" class="form-control me-2"
         placeholder="Buscar por nombre o SKU..."
         value="&lt;?= htmlspecialchars($_GET['q'] ?? '') ?&gt;"&gt;
  &lt;button class="btn btn-outline-primary"&gt;Buscar&lt;/button&gt;
&lt;/form&gt;

&lt;?php foreach ($productos as $p): ?&gt;
  &lt;tr&gt;
    &lt;td&gt;&lt;?= htmlspecialchars($p["nombre"]) ?&gt;&lt;/td&gt;
    &lt;td&gt;$&lt;?= number_format((float)$p["precio"], 2) ?&gt;&lt;/td&gt;
  &lt;/tr&gt;
&lt;?php endforeach; ?&gt;
  </code></pre>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Diagramas de Arquitectura</h2>

  <h3 style="margin-bottom:6px;">Modelo de Contexto</h3>
  <img
    src="https://github.com/user-attachments/assets/8e40911f-42c3-4f43-a88f-2dcf12401dd3"
    alt="Modelo de Contexto"
    style="max-width:100%; height:auto; border:1px solid #d0d7de; border-radius:8px; padding:6px; margin:10px 0 16px 0;"
  >

  <h3 style="margin-bottom:6px;">Modelo de Desarrollo (Arquitectura por capas / MVC)</h3>
  <img
    src="https://github.com/user-attachments/assets/4dc16625-be79-4b5a-affb-4a6566f4370f"
    alt="Modelo de Desarrollo - Arquitectura"
    style="max-width:100%; height:auto; border:1px solid #d0d7de; border-radius:8px; padding:6px; margin:10px 0 16px 0;"
  >

  <h3 style="margin-bottom:6px;">Modelo Físico (Despliegue)</h3>
  <img
    src="https://github.com/user-attachments/assets/2950b24a-5d29-49df-b77b-0b3d7fa36b69"
    alt="Modelo Físico"
    style="max-width:100%; height:auto; border:1px solid #d0d7de; border-radius:8px; padding:6px; margin:10px 0 16px 0;"
  >

  <h3 style="margin-bottom:6px;">Modelo de Escenario (Flujo general)</h3>
  <img
    src="https://github.com/user-attachments/assets/ff4c6524-9ec1-4937-8685-a9fa6dd6f952"
    alt="Modelo de Escenario - General"
    style="max-width:100%; height:auto; border:1px solid #d0d7de; border-radius:8px; padding:6px; margin:10px 0 0 0;"
  >
</section>


<hr>

<h2>Patrones de diseño utilizados</h2>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0; background:#f6f8fa;">
  <p style="margin:0; line-height:1.6;">
    A continuación se listan los patrones utilizados en MegaSantiago, indicando su ubicación dentro del proyecto y un ejemplo
    representativo de código basado en los archivos reales del repositorio.
  </p>
</section>

<table style="width:100%; border-collapse:collapse; margin-top:12px;">
  <thead>
    <tr style="background:#f6f8fa;">
      <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Patrón</th>
      <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Dónde se usa (archivo/ruta)</th>
      <th style="border:1px solid #d0d7de; padding:8px; text-align:left;">Propósito</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="border:1px solid #d0d7de; padding:8px;"><strong>Front Controller</strong></td>
      <td style="border:1px solid #d0d7de; padding:8px;"><code>index.php</code>, <code>.htaccess</code></td>
      <td style="border:1px solid #d0d7de; padding:8px;">Centraliza el enrutamiento en un único punto de entrada.</td>
    </tr>
    <tr>
      <td style="border:1px solid #d0d7de; padding:8px;"><strong>MVC</strong></td>
      <td style="border:1px solid #d0d7de; padding:8px;"><code>Controller/</code>, <code>Model/</code>, <code>View/</code></td>
      <td style="border:1px solid #d0d7de; padding:8px;">Separa lógica de negocio, control de flujo y presentación.</td>
    </tr>
    <tr>
      <td style="border:1px solid #d0d7de; padding:8px;"><strong>Singleton</strong></td>
      <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/DB/DBConnection.php</code></td>
      <td style="border:1px solid #d0d7de; padding:8px;">Garantiza una única instancia de conexión PDO por request.</td>
    </tr>
    <tr>
      <td style="border:1px solid #d0d7de; padding:8px;"><strong>DAO</strong></td>
      <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/DAO/*.php</code> (ej: <code>ProductoDAO.php</code>, <code>UsuarioDAO.php</code>)</td>
      <td style="border:1px solid #d0d7de; padding:8px;">Encapsula SQL y acceso a datos usando consultas preparadas.</td>
    </tr>
    <tr>
      <td style="border:1px solid #d0d7de; padding:8px;"><strong>Service Layer</strong></td>
      <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/Service/*.php</code> (ej: <code>PayPalService.php</code>, <code>AuthService.php</code>)</td>
      <td style="border:1px solid #d0d7de; padding:8px;">Centraliza reglas de negocio, validaciones y transacciones.</td>
    </tr>
    <tr>
      <td style="border:1px solid #d0d7de; padding:8px;"><strong>Factory Method</strong></td>
      <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/Factory/*ServiceFactory.php</code></td>
      <td style="border:1px solid #d0d7de; padding:8px;">Crea servicios con sus dependencias (DAO/otros) de forma controlada.</td>
    </tr>
    <tr>
      <td style="border:1px solid #d0d7de; padding:8px;"><strong>Template Method</strong></td>
      <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/Factory/BaseServiceFactory.php</code></td>
      <td style="border:1px solid #d0d7de; padding:8px;">Define el “paso general” <code>create()</code> y delega a <code>factoryMethod()</code>.</td>
    </tr>
    <tr>
      <td style="border:1px solid #d0d7de; padding:8px;"><strong>Dependency Injection</strong></td>
      <td style="border:1px solid #d0d7de; padding:8px;"><code>Model/Factory/AuthServiceFactory.php</code></td>
      <td style="border:1px solid #d0d7de; padding:8px;">Inyecta DAO y dependencias en constructores de servicios.</td>
    </tr>
  </tbody>
</table>

<hr>

<h2>Ejemplos de código (visibles en GitHub Wiki)</h2>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h3 style="margin-top:0;">1) Singleton: conexión PDO</h3>
  <p style="margin:0 0 10px 0; line-height:1.6;"><strong>Archivo:</strong> <code>Model/DB/DBConnection.php</code></p>

  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
class DBConnection {
  private static $instance = null;

  public static function getInstance() {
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
}
  </code></pre>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h3 style="margin-top:0;">2) Factory Method + Template Method</h3>
  <p style="margin:0 0 10px 0; line-height:1.6;">
    <strong>Archivos:</strong> <code>Model/Factory/BaseServiceFactory.php</code>, <code>Model/Factory/AuthServiceFactory.php</code>
  </p>

  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
interface ServiceFactory {
  public function create(PDO $pdo): object;
}

abstract class BaseServiceFactory implements ServiceFactory {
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
}
  </code></pre>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h3 style="margin-top:0;">3) Service Layer: PayPal</h3>
  <p style="margin:0 0 10px 0; line-height:1.6;"><strong>Archivo:</strong> <code>Model/Service/PayPalService.php</code></p>

  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
public function createOrderFromCart(array $cartItems): array {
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
}
  </code></pre>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h3 style="margin-top:0;">4) DAO: búsqueda/listado (consultas preparadas)</h3>
  <p style="margin:0 0 10px 0; line-height:1.6;">
    <strong>Archivo:</strong> <code>Model/DAO/ProductoDAO.php</code> (u otro DAO equivalente)
  </p>

  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
$stmt = $this-&gt;pdo-&gt;prepare($sql);
$stmt-&gt;execute($params);
return $stmt-&gt;fetchAll(PDO::FETCH_ASSOC) ?: [];
  </code></pre>
</section>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h3 style="margin-top:0;">5) Vista: ejemplo visible</h3>
  <p style="margin:0 0 10px 0; line-height:1.6;">
    <strong>Archivo:</strong> <code>View/admin/productos/index.view.php</code>
  </p>

  <pre style="background:#0b1020; color:#e6edf3; border-radius:8px; padding:12px; overflow:auto; border:1px solid #d0d7de;"><code>
&lt;form method="GET" class="d-flex w-50"&gt;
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
&lt;?php endforeach; ?&gt;
  </code></pre>
</section>
