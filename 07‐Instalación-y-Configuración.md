<h1>Instalación y Configuración</h1>

<hr>

<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;background:#f6f8fa;">
  <p style="margin:0;line-height:1.6;">
    Esta sección describe cómo desplegar <strong>MegaSantiago</strong> en un dominio (InfinityFree).
    El proceso es simple: <strong>subir el proyecto</strong> y <strong>configurar base de datos + credenciales</strong>.
  </p>
</section>

<!-- ========================= -->
<!-- REQUISITOS -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h2 style="margin-top:0;">Requisitos</h2>

  <ul style="margin:10px 0 0 18px;line-height:1.8;">
    <li>Hosting con soporte para <strong>PHP</strong> y <strong>MySQL</strong> (InfinityFree).</li>
    <li>Acceso a <strong>File Manager</strong> o FTP.</li>
    <li>Credenciales de <strong>MySQL</strong> del hosting.</li>
    <li>Credenciales de <strong>PayPal</strong> (Client ID y Secret).</li>
  </ul>
</section>

<!-- ========================= -->
<!-- SUBIR PROYECTO -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h2 style="margin-top:0;">Paso 1: Subir el proyecto al dominio</h2>

  <ol style="margin:10px 0 0 18px;line-height:1.8;">
    <li>Ingresar al panel de <strong>InfinityFree</strong>.</li>
    <li>Abrir <strong>File Manager</strong>.</li>
    <li>Subir la carpeta del proyecto (<code>MegaSantiagoFront/</code>) al directorio público (<code>htdocs/</code>).</li>
    <li>Verificar que exista el archivo <code>index.php</code>.</li>
    <li>Confirmar que el archivo <code>.htaccess</code> esté presente.</li>
  </ol>

  <div style="text-align:center;margin-top:16px;">
    <img src="https://github.com/user-attachments/assets/bc1fc90a-5e39-4796-b82c-e930064160eb"
         alt="Subir proyecto a InfinityFree"
         style="max-width:420px;width:100%;border-radius:8px;">
  </div>

  <p style="margin-top:12px;color:#57606a;">
    Nota: Si el proyecto se encuentra en una subcarpeta, las rutas siguen funcionando
    gracias al cálculo automático de <code>PROJECT_BASE</code>.
  </p>
</section>

<!-- ========================= -->
<!-- BASE DE DATOS -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h2 style="margin-top:0;">Paso 2: Crear la base de datos en el dominio</h2>

  <ol style="margin:10px 0 0 18px;line-height:1.8;">
    <li>Ingresar a <strong>MySQL Databases</strong> en el panel del hosting.</li>
    <li>Crear una nueva base de datos.</li>
    <li>Asignar un usuario MySQL.</li>
    <li>Importar el archivo <code>.sql</code> desde phpMyAdmin.</li>
  </ol>

  <div style="text-align:center;margin-top:16px;">
    <img src="https://github.com/user-attachments/assets/220dbce4-9de2-4e13-a5af-3566ca59d7b7"
         alt="Creación de base de datos"
         style="max-width:420px;width:100%;border-radius:8px;">
  </div>

  <p style="margin-top:12px;">
    <strong>Estructura de la base de datos del proyecto:</strong><br>
    <a href="https://drive.google.com/file/d/1JUdpcKAWNsCiyLOEujkscwdQCGYOqVGe/view?usp=sharing" target="_blank">
      Ver diagrama de la base de datos
    </a>
  </p>
</section>

<!-- ========================= -->
<!-- CREDENCIALES BD -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h2 style="margin-top:0;">Paso 3: Configurar credenciales de la base de datos</h2>

  <p style="line-height:1.6;">
    Editar el archivo de configuración para conectar el sistema con la base de datos creada.
  </p>

  <p><strong>Archivo:</strong> <code>Model/Config/credenciales.php</code></p>

  <ul style="margin:10px 0 0 18px;line-height:1.8;">
    <li>Actualizar <code>$host</code>, <code>$port</code>, <code>$dbname</code>.</li>
    <li>Configurar <code>$user</code> y <code>$pass</code> con los datos del hosting.</li>
  </ul>
</section>

<!-- ========================= -->
<!-- PAYPAL -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h2 style="margin-top:0;">Paso 4: Configurar credenciales de PayPal</h2>

  <p style="line-height:1.6;">
    Actualizar las credenciales para habilitar el pago en línea.
  </p>

  <p><strong>Archivo:</strong> <code>Model/Config/paypal_credentials.php</code></p>

  <ul style="margin:10px 0 0 18px;line-height:1.8;">
    <li>Configurar <code>clientId</code>.</li>
    <li>Configurar <code>secret</code>.</li>
    <li>Definir el modo (<code>sandbox</code> o <code>live</code>).</li>
  </ul>
</section>

<!-- ========================= -->
<!-- VERIFICACIÓN -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de;border-radius:10px;padding:16px;margin:16px 0;">
  <h2 style="margin-top:0;">Verificación del sistema</h2>

  <ul style="margin:10px 0 0 18px;line-height:1.8;">
    <li>Acceder a la URL del dominio.</li>
    <li>Verificar carga correcta de CSS y JavaScript.</li>
    <li>Probar inicio de sesión.</li>
    <li>Realizar una compra de prueba con PayPal.</li>
    <li>Confirmar registro del pedido y vaciado del carrito.</li>
  </ul>

  <div style="text-align:center;margin-top:16px;">
    <img src="https://github.com/user-attachments/assets/8a95b368-6580-40d3-89d7-8cc1ca26718a"
         alt="Verificación del sistema"
         style="max-width:420px;width:100%;border-radius:8px;">
  </div>
</section>
