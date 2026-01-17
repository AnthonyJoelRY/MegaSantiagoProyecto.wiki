<h1>Tecnologías Utilizadas</h1>

<hr>

<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0; background:#f6f8fa;">
  <p style="margin:0; line-height:1.6;">
    El desarrollo del sistema <strong>MegaSantiago</strong> se realizó utilizando tecnologías web
    ampliamente adoptadas, priorizando estabilidad, compatibilidad con hosting compartido
    (InfinityFree) y facilidad de mantenimiento. A continuación se describen las principales tecnologías
    empleadas y su rol dentro del proyecto.
  </p>
</section>

<!-- ========================= -->
<!-- BACKEND -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Backend</h2>

  <table style="width:100%; border-collapse:collapse; margin-top:12px;">
    <thead>
      <tr>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left; background:#ffffff;">Tecnología</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left; background:#ffffff;">Uso en el proyecto</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">Referencia</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;"><strong>PHP 8</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;">
          Lenguaje principal del backend. Implementa la arquitectura MVC, controladores,
          servicios, DAOs y lógica de negocio.
        </td>
        <td style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">
          <img src="https://github.com/user-attachments/assets/179fb7e3-277d-4510-b85c-8c85001c9531"
               alt="PHP 8"
               style="max-width:90px; height:auto; display:block; margin:0 auto;">
        </td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;"><strong>PDO</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;">
          Acceso a base de datos mediante consultas preparadas, manejo de transacciones
          y prevención de inyección SQL.
        </td>
        <td style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">
          <img src="https://github.com/user-attachments/assets/d2dbae1f-c92b-40a6-a1f6-05fd12112327"
               alt="PDO"
               style="max-width:60px; height:auto; display:block; margin:0 auto;">
        </td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;"><strong>Apache</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;">
          Servidor web utilizado en local (XAMPP) y en hosting, con reglas de reescritura
          para el Front Controller.
        </td>
        <td style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">
          <img src="https://github.com/user-attachments/assets/a0b27b0f-9b3d-423c-8745-bc399403eac3"
               alt="Apache"
               style="max-width:90px; height:auto; display:block; margin:0 auto;">
        </td>
      </tr>
    </tbody>
  </table>
</section>

<!-- ========================= -->
<!-- BASE DE DATOS -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Base de Datos</h2>

  <table style="width:100%; border-collapse:collapse; margin-top:12px;">
    <thead>
      <tr>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left; background:#ffffff;">Tecnología</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left; background:#ffffff;">Uso en el proyecto</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">Referencia</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;"><strong>MySQL</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;">
          Almacenamiento de datos del sistema: usuarios, productos, pedidos,
          inventario por sucursal, direcciones y registros de pago.
        </td>
        <td style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">
          <img src="https://github.com/user-attachments/assets/a25f9710-4928-45fa-ac67-bb423c4fa7d6"
               alt="MySQL"
               style="max-width:80px; height:auto; display:block; margin:0 auto;">
        </td>
      </tr>
    </tbody>
  </table>
</section>

<!-- ========================= -->
<!-- FRONTEND -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Frontend</h2>

  <table style="width:100%; border-collapse:collapse; margin-top:12px;">
    <thead>
      <tr>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left; background:#ffffff;">Tecnología</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left; background:#ffffff;">Uso en el proyecto</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">Referencia</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;"><strong>HTML5</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;">
          Estructura de las vistas públicas y del panel administrativo.
        </td>
        <td style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">
          <img src="https://github.com/user-attachments/assets/e22258e5-06f4-4599-aab1-4aa26d531a68"
               alt="HTML5"
               style="max-width:55px; height:auto; display:block; margin:0 auto;">
        </td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;"><strong>CSS3</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;">
          Estilos personalizados y adaptación visual del sitio.
        </td>
        <td style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">
          <img src="https://github.com/user-attachments/assets/45bcd255-b775-47f5-82a0-0555b7edfa14"
               alt="CSS3"
               style="max-width:70px; height:auto; display:block; margin:0 auto;">
        </td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;"><strong>Bootstrap 5</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;">
          Maquetación responsiva del panel administrativo, formularios y tablas.
        </td>
        <td style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">
          <img src="https://github.com/user-attachments/assets/08787dd6-2563-4fdc-ab7f-854c3750e079"
               alt="Bootstrap 5"
               style="max-width:90px; height:auto; display:block; margin:0 auto;">
        </td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;"><strong>JavaScript (Vanilla)</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;">
          Consumo de APIs internas (fetch), validaciones en frontend y
          comunicación con PayPal.
        </td>
        <td style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">
          <img src="https://github.com/user-attachments/assets/3c03d55c-432f-499e-aa82-35b9effd6299"
               alt="JavaScript"
               style="max-width:55px; height:auto; display:block; margin:0 auto;">
        </td>
      </tr>
    </tbody>
  </table>
</section>

<!-- ========================= -->
<!-- SERVICIOS EXTERNOS -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Servicios Externos</h2>

  <table style="width:100%; border-collapse:collapse; margin-top:12px;">
    <thead>
      <tr>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left; background:#ffffff;">Servicio</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left; background:#ffffff;">Uso en el proyecto</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">Referencia</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;"><strong>PayPal API</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;">
          Procesamiento de pagos en línea mediante creación y captura de órdenes
          desde el backend.
        </td>
        <td style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">
          <img src="https://github.com/user-attachments/assets/6ceb89ae-29aa-4563-85c1-c48ef305a1f0"
               alt="PayPal"
               style="max-width:85px; height:auto; display:block; margin:0 auto;">
        </td>
      </tr>
    </tbody>
  </table>
</section>

<!-- ========================= -->
<!-- HERRAMIENTAS -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Herramientas de Desarrollo</h2>

  <table style="width:100%; border-collapse:collapse; margin-top:12px;">
    <thead>
      <tr>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left; background:#ffffff;">Herramienta</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left; background:#ffffff;">Propósito</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">Referencia</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;"><strong>XAMPP</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;">
          Entorno de desarrollo local con Apache, PHP y MySQL.
        </td>
        <td style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">
          <img src="https://github.com/user-attachments/assets/85223cb0-af25-444b-a707-516f9ebb5a37"
               alt="XAMPP"
               style="max-width:90px; height:auto; display:block; margin:0 auto;">
        </td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;"><strong>GitHub</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;">
          Control de versiones y documentación del proyecto mediante GitHub Wiki.
        </td>
        <td style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">
          <img src="https://github.com/user-attachments/assets/79c958bd-1de8-4ea5-a74c-127f9ffd16d2"
               alt="GitHub"
               style="max-width:85px; height:auto; display:block; margin:0 auto;">
        </td>
      </tr>
    </tbody>
  </table>
</section>

<!-- ========================= -->
<!-- HOSTING Y DESPLIEGUE -->
<!-- ========================= -->
<section style="border:1px solid #d0d7de; border-radius:10px; padding:16px; margin:16px 0;">
  <h2 style="margin-top:0;">Hosting y Despliegue</h2>

  <table style="width:100%; border-collapse:collapse; margin-top:12px;">
    <thead>
      <tr>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left; background:#ffffff;">Tecnología / Servicio</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:left; background:#ffffff;">Uso en el proyecto</th>
        <th style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">Referencia</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;"><strong>InfinityFree</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;">
          Hosting utilizado para el despliegue del sistema en producción.
          Permite ejecutar PHP, manejar bases de datos MySQL y publicar el portal web
          en un dominio accesible públicamente.
        </td>
        <td style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">
          <img src="https://github.com/user-attachments/assets/f25fda42-4457-4340-bec5-4e33e3387761"
               alt="InfinityFree"
               style="max-width:65px; height:auto; display:block; margin:0 auto;">
        </td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;"><strong>Apache (Hosting)</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;">
          Servidor web provisto por InfinityFree, configurado mediante
          <code>.htaccess</code> para soportar el Front Controller y URLs limpias.
        </td>
        <td style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">
          <img src="https://github.com/user-attachments/assets/056fe4e4-e06b-4a44-94a8-6792297a3707"
               alt="Apache Hosting"
               style="max-width:85px; height:auto; display:block; margin:0 auto;">
        </td>
      </tr>
      <tr>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;"><strong>MySQL (Hosting)</strong></td>
        <td style="border:1px solid #d0d7de; padding:8px; background:#ffffff;">
          Base de datos remota utilizada en producción para almacenar la información
          del sistema (usuarios, productos, pedidos, inventario y pagos).
        </td>
        <td style="border:1px solid #d0d7de; padding:8px; text-align:center; background:#ffffff;">
          <img src="https://github.com/user-attachments/assets/da4dd1f8-c19d-4cd4-8cd9-b6e0ff3ba19d"
               alt="MySQL Hosting"
               style="max-width:85px; height:auto; display:block; margin:0 auto;">
        </td>
      </tr>
    </tbody>
  </table>
</section>
