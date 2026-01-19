<h1>API de Sincronización / Exportación de BD (MegaSantiago → Nuestra BD)</h1>

<p>
  Esta sección documenta el <strong>funcionamiento de la API</strong> que permite
  <strong>exportar información desde el sistema MegaSantiago</strong> y
  <strong>sincronizarla/importarla en nuestra base de datos</strong>.
</p>

<hr />

<h2>1. Objetivo</h2>
<ul>
  <li>
    Permitir la <strong>integración de datos</strong> entre el sistema externo (MegaSantiago) y nuestro sistema,
    para mantener información actualizada (principalmente <strong>catálogo de productos</strong>).
  </li>
  <li>
    Ejecutar la sincronización de forma <strong>controlada</strong>, registrando el estado de la última ejecución
    y evitando duplicados o inconsistencias.
  </li>
</ul>

<h2>2. Alcance (qué sincroniza)</h2>
<ul>
  <li><strong>Entidad soportada actualmente:</strong> <code>productos</code></li>
  <li>
    El diseño permite extender a más entidades en el futuro (por ejemplo: categorías, proveedores, etc.)
    mediante el archivo de mapeo (<code>sync_map.php</code>).
  </li>
</ul>

<h2>3. Arquitectura (visión general)</h2>
<ul>
  <li>
    <strong>MegaSantiago expone la API</strong> (servidor remoto) mediante:
    <code>Controller/SyncController.php</code>
  </li>
  <li>
    <strong>Nuestro sistema consume la API</strong> (lado administrador) mediante:
    <code>Controller/AdminSyncController.php</code>
  </li>
  <li>
    La sincronización usa un <strong>token Bearer</strong> (API Key) para autenticar la comunicación.
  </li>
</ul>

<h2>4. Flujo de sincronización (paso a paso)</h2>
<ol>
  <li>
    El <strong>Administrador</strong> ejecuta una acción de importación desde el panel (o endpoint interno).
  </li>
  <li>
    Nuestro sistema consulta el estado de sincronización para saber desde qué fecha traer cambios
    (<code>since</code>).
  </li>
  <li>
    Se llama a la API remota de MegaSantiago (<code>pull</code>) para obtener registros modificados desde la última sincronización.
  </li>
  <li>
    Los datos recibidos se <strong>mapean</strong> a nuestra estructura local y se realizan inserciones/actualizaciones.
  </li>
  <li>
    Se registra el resultado en una tabla de control (<code>sync_control</code>) indicando:
    última sync, estado (<code>OK</code>/<code>ERROR</code>) y mensaje.
  </li>
</ol>

<hr />

<h2>5. API Remota (MegaSantiago) – SyncController</h2>
<p>
  Archivo principal en el proyecto que <strong>expone</strong> la exportación:
  <code>Controller/SyncController.php</code>
</p>

<h3>5.1 Autenticación (Bearer Token)</h3>
<p>
  La API exige un header:
</p>
<pre><code>Authorization: Bearer &lt;SYNC_API_KEY&gt;</code></pre>

<p>
  La verificación se realiza así (extracto):
</p>
<pre><code class="language-php">// Controller/SyncController.php (extracto)
private function verifyAuth(): void {
  $auth = $_SERVER['HTTP_AUTHORIZATION'] ?? '';
  if (!preg_match('/Bearer\\s+(.*)$/i', $auth, $m)) {
    $this->jsonError("Unauthorized", 401);
  }
  $token = trim($m[1]);
  if ($token !== SYNC_API_KEY) {
    $this->jsonError("Forbidden", 403);
  }
}</code></pre>

<h3>5.2 Endpoint: Status</h3>
<p><strong>Propósito:</strong> comprobar que la API está activa y lista.</p>
<pre><code>GET /Controller/SyncController.php?accion=status</code></pre>

<p><strong>Respuesta:</strong> confirma estado y entidades habilitadas.</p>

<h3>5.3 Endpoint: Pull (exportación incremental)</h3>
<p>
  <strong>Propósito:</strong> exportar registros de una entidad (ej. productos) desde una fecha determinada.
  Esto hace la sincronización eficiente porque trae solo cambios.
</p>

<pre><code>GET /Controller/SyncController.php?accion=pull&amp;entidad=productos&amp;since=2026-01-01 00:00:00</code></pre>

<p><strong>Lógica principal (extracto):</strong></p>
<pre><code class="language-php">// Controller/SyncController.php (extracto)
private function actionPull(): void {
  $entidad = $_GET['entidad'] ?? '';
  $since = $_GET['since'] ?? null;

  $map = SYNC_MAP[$entidad] ?? null;
  if (!$map) $this->jsonError("Entidad inválida", 400);

  $table = $map['table'];
  $updatedAt = $map['updated_at'];

  $sql = "SELECT * FROM {$table}";
  $params = [];
  if ($since) {
    $sql .= " WHERE {$updatedAt} &gt; ?";
    $params[] = $since;
  }
  $st = $this->pdo-&gt;prepare($sql);
  $st-&gt;execute($params);

  $rows = $st-&gt;fetchAll(PDO::FETCH_ASSOC);
  echo json_encode([
    'ok' =&gt; true,
    'entidad' =&gt; $entidad,
    'count' =&gt; count($rows),
    'data' =&gt; $rows
  ]);
}</code></pre>

<h3>5.4 Mapeo de Entidades (SYNC_MAP)</h3>
<p>
  La API define qué tablas se exponen y qué campo se usa para control incremental (<code>updated_at</code>):
</p>

<pre><code class="language-php">// Model/Config/sync_map.php (extracto)
define('SYNC_MAP', [
  'productos' =&gt; [
    'table' =&gt; 'productos',
    'pk' =&gt; 'id',
    'updated_at' =&gt; 'updated_at',
  ],
]);</code></pre>

<hr />

<h2>6. Consumidor Local – AdminSyncController (Importación en nuestra BD)</h2>
<p>
  Archivo principal en el proyecto que <strong>consume</strong> la API y ejecuta la importación:
  <code>Controller/AdminSyncController.php</code>
</p>

<h3>6.1 Restricción por rol (solo Administrador)</h3>
<p>
  Antes de ejecutar importaciones, se valida sesión y rol:
</p>
<pre><code class="language-php">// Controller/AdminSyncController.php (extracto)
private function requireAdmin(): void {
  if (!isset($_SESSION['usuario'])) {
    header('Location: /Mega_Santiago/View/auth/login.php');
    exit;
  }
  if (($_SESSION['usuario']['rol'] ?? 0) != 1) {
    http_response_code(403);
    echo "Acceso denegado";
    exit;
  }
}</code></pre>

<h3>6.2 Endpoint interno: Importar entidad (pull → upsert)</h3>
<pre><code>GET /Controller/AdminSyncController.php?accion=import&amp;entidad=productos</code></pre>

<p>
  Este endpoint llama al servicio de sincronización que:
  <strong>consulta la API remota</strong>, recibe datos y luego <strong>inserta/actualiza</strong> en nuestra BD.
</p>

<h3>6.3 Servicio de sincronización (SyncAdminService)</h3>
<p>
  Este servicio centraliza la ejecución:
</p>
<pre><code class="language-php">// Model/Service/SyncAdminService.php (extracto)
public function import(string $entidad): array {
  return $this-&gt;manager-&gt;pullFromRemote($entidad);
}

public function status(string $entidad): array {
  return $this-&gt;manager-&gt;getState($entidad);
}</code></pre>

<hr />

<h2>7. Motor de sincronización – SyncManager</h2>
<p>
  <code>SyncManager</code> es el núcleo del proceso:
</p>
<ul>
  <li>Lee el estado (<code>sync_control</code>)</li>
  <li>Construye el request al remoto (con Bearer token)</li>
  <li>Procesa la respuesta</li>
  <li>Aplica inserción/actualización local</li>
  <li>Registra OK/ERROR</li>
</ul>

<h3>7.1 Registro y control de ejecuciones (sync_control)</h3>
<p>
  Si no existe, se crea automáticamente:
</p>
<pre><code class="language-php">// Model/Sync/SyncControlDAO.php (extracto)
CREATE TABLE IF NOT EXISTS sync_control (
  id INT AUTO_INCREMENT PRIMARY KEY,
  entidad VARCHAR(50) NOT NULL UNIQUE,
  last_sync_local DATETIME NULL,
  last_sync_external DATETIME NULL,
  estado ENUM('OK','ERROR') DEFAULT 'OK',
  mensaje TEXT NULL,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);</code></pre>

<h3>7.2 Manejo de conflictos</h3>
<p>
  Para evitar que datos inconsistentes dañen el sistema, existe un resolutor de conflictos:
</p>
<ul>
  <li>
    Si un producto viene con estado inválido o campos críticos vacíos,
    puede ajustarse o bloquearse según reglas definidas.
  </li>
  <li>
    La idea es mantener integridad de datos y registrar errores sin romper todo el proceso.
  </li>
</ul>

<pre><code class="language-php">// Model/Sync/ConflictResolver.php (extracto)
public function resolve(string $entidad, array $row): array {
  // Aquí se aplican reglas de normalización/validación por entidad
  return $row;
}</code></pre>

<hr />

<h2>8. Configuración requerida</h2>

<h3>8.1 Configuración de la API (token y URL)</h3>
<p>
  La sincronización depende de variables definidas en:
  <code>Model/Config/sync.php</code>
</p>

<pre><code class="language-php">// Model/Config/sync.php (estructura general)
define('SYNC_REMOTE_URL', 'https://SERVIDOR_REMOTO/Mega_Santiago');
define('SYNC_API_KEY', '**********'); // NO publicar la clave en la wiki
define('SYNC_ENABLED_ENTITIES', ['productos']);</code></pre>

<p>
  <strong>Importante:</strong> por seguridad, la API key no debe subirse visible al repositorio si el repo es público.
  Idealmente se mueve a variables de entorno o a un archivo fuera de versionado.
</p>

<hr />

<h2>9. Ejemplos de uso (pruebas rápidas)</h2>

<h3>9.1 Probar la API remota (Status)</h3>
<pre><code>curl -H "Authorization: Bearer &lt;SYNC_API_KEY&gt;" \
"https://SERVIDOR_REMOTO/Mega_Santiago/Controller/SyncController.php?accion=status"</code></pre>

<h3>9.2 Exportar productos desde una fecha (Pull)</h3>
<pre><code>curl -H "Authorization: Bearer &lt;SYNC_API_KEY&gt;" \
"https://SERVIDOR_REMOTO/Mega_Santiago/Controller/SyncController.php?accion=pull&amp;entidad=productos&amp;since=2026-01-01 00:00:00"</code></pre>

<h3>9.3 Ejecutar importación en nuestro sistema (Admin)</h3>
<pre><code>https://NUESTRO_SISTEMA/Controller/AdminSyncController.php?accion=import&amp;entidad=productos</code></pre>

<hr />

<h2>10. Extender la API a nuevas entidades</h2>
<p>
  Para agregar nuevas entidades (por ejemplo <code>categorias</code>), se debe:
</p>
<ol>
  <li>Crear/confirmar tabla remota y campo <code>updated_at</code></li>
  <li>Agregar entidad en <code>SYNC_MAP</code></li>
  <li>Habilitarla en <code>SYNC_ENABLED_ENTITIES</code></li>
  <li>Implementar el mapeo de campos local (si la estructura difiere)</li>
  <li>Probar con <code>status</code> y luego con <code>pull</code></li>
</ol>

<hr />

<h2>11. Errores comunes y solución</h2>
<ul>
  <li>
    <strong>401 Unauthorized:</strong> no se envió el header <code>Authorization</code>.
  </li>
  <li>
    <strong>403 Forbidden:</strong> el token es incorrecto o no coincide con <code>SYNC_API_KEY</code>.
  </li>
  <li>
    <strong>Entidad inválida:</strong> la entidad no existe en <code>SYNC_MAP</code> o no está habilitada.
  </li>
  <li>
    <strong>No se actualiza nada:</strong> el <code>since</code> está muy reciente o el remoto no está actualizando el <code>updated_at</code>.
  </li>
  <li>
    <strong>Importación falla:</strong> revisar el estado registrado en <code>sync_control</code> (mensaje y estado ERROR).
  </li>
</ul>

<hr />

<h2>12. Archivos clave (referencia)</h2>
<ul>
  <li><code>Controller/SyncController.php</code> (API remota exportación / pull)</li>
  <li><code>Controller/AdminSyncController.php</code> (ejecución importación en nuestro sistema)</li>
  <li><code>Model/Service/SyncAdminService.php</code> (servicio de sincronización)</li>
  <li><code>Model/Sync/SyncManager.php</code> (núcleo del proceso)</li>
  <li><code>Model/Config/sync.php</code> (URL, token, entidades)</li>
  <li><code>Model/Config/sync_map.php</code> (map de entidades ↔ tablas)</li>
  <li><code>Model/Sync/SyncControlDAO.php</code> (tabla de control de sincronización)</li>
</ul>
