<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Mi blog personal</title>
  <link rel="stylesheet" href="index.css">
</head>
<body>
  <header>
    <h1>Buenas! Soy Diegblnc y soy fotógrafo y programador</h1>

  </header>
  <nav>
    <ul>
      <li><a href="#sobre-mi">Sobre mí</a></li>
      <li><a href="#proyectos">Proyectos</a></li>
      <li><a href="#contacto">Contacto</a></li>
    </ul>
  </nav>
  <main>
    <section id="sobre-mi">
      <h2>Sobre mí</h2>
      <p>¡Hola! Mi nombre es Diego Blanco y soy un apasionado de la fotografía y la programación. Desde muy joven, siempre me ha gustado capturar momentos únicos con mi cámara y crear sitios web dinámicos y funcionales.</p>
      <p>Estudio la ESO, y durante mis estudios descubrí mi interés en la ciberseguridad y la fotografía.</p>
      <p>En mi tiempo libre, me encanta viajar y explorar nuevos lugares con mi cámara, y también me gusta compartir mis conocimientos y experiencias en mi blog personal.</p>
    </section>
    <section id="proyectos">
      <h2>Proyectos</h2>
      <ul>
        <li>
          <h3>Proyecto fotográfico "Paisajes urbanos"</h3>
          <p>Este proyecto consistió en capturar la belleza de los paisajes urbanos en distintas ciudades del mundo. Puedes ver algunas de las fotos en mi cuenta de Instagram.</p>
          <a href="https://www.instagram.com/diegblnc_photo/">Ver en Instagram</a>
        </li>
        <li>
          <h3>Recuadros de fotos</h3>
          <p>Aquí puedes ver algunas de mis fotos favoritas:</p>
          <div class="fotos">
            <div class="foto">
              <img src="fotos/DSCF0043.JPG" alt="Una vaca muy bonita en su habitat natural">
              <div class="titulo-foto">Foto 1</div>
            </div>
            <div class="foto">
              <img src="foto2.jpg" alt="Foto 2">
              <div class="titulo-foto">Foto 2</div>
            </div>
            <div class="foto">
              <img src="foto3.jpg" alt="Foto 3">
              <div class="titulo-foto">Foto 3</div>
            </div>
          </div>
        </li>
      </ul>
    </section>
        <li>
          <h3>Proyecto de programación "Mi página web"</h3>
          <p>Este proyecto consite en está página web, es decir que está página web es uno de mis proyectos sobre la programación en el cual puedo subir todo lo que quiera sobre mí.</p>
        </li>
      </ul>
    </section>
    <section id="contacto">
      <h2>Contacto</h2>
      <form action="enviar.php" method="POST">
        <div>
          <label for="nombre">Nombre:</label>
          <input type="text" id="nombre" name="nombre" required>
          <span class="error"></span>
        </div>
        <div>
          <label for="email">Email:</label>
          <input type="email" id="email" name="email" required>
          <span class="error"></span>
        </div>
        <div>
          <label for="mensaje">Mensaje:</label>
          <textarea id="mensaje" name="mensaje" required></textarea>
          <span class="error"></span>
        </div>
        <button type="submit">Enviar</button>
      </form>
      <div id="mensaje-exito" style="display: none;">Gracias por su mensaje. Nos pondremos en contacto con usted pronto.</div>      
    </section> </main>
    <footer>
      <p>Puedes seguirme en mis redes sociales o visitar mi redes para ver más de mi trabajo:</p>
      <ul>
        <li><a href="https://www.instagram.com/diegblnc_photo/">Instagram</a></li>
        <li><a href="https://twitter.com/ElpatoGmr">Twitter</a></li>
        <p>Copyright Diegblnc ©</p>
      </ul>
    </footer>
  </body>
  </html>