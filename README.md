<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hoja de Vida del Personaje - Tangerine</title>

    <style>
        body {
            margin: 0;
            font-family: "Segoe UI", Arial, sans-serif;
            background-color: #e8f0ff;
            color: #1a2a41;
        }

        header {
            background: linear-gradient(135deg, #1e3c72, #2a5298);
            color: white;
            text-align: center;
            padding: 50px 20px;
        }

        header h1 {
            font-size: 3rem;
            margin: 0;
        }

        .container {
            max-width: 900px;
            margin: 40px auto;
            background: white;
            padding: 30px;
            border-radius: 12px;
            box-shadow: 0 4px 20px rgba(0, 50, 130, 0.2);
        }

        .foto {
            text-align: center;
        }

        .foto img {
            width: 180px;
            height: 180px;
            object-fit: cover;
            border-radius: 50%;
            border: 4px solid #2a5298;
        }

        h2 {
            color: #1e3c72;
            border-left: 6px solid #2a5298;
            padding-left: 10px;
            margin-top: 40px;
        }

        .datos-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            padding: 10px 0;
        }

        .dato {
            background: #d9e6ff;
            padding: 15px;
            border-radius: 8px;
            border-left: 4px solid #2a5298;
        }

        .lista {
            list-style: none;
            padding: 0;
        }

        .lista li {
            background: #edf3ff;
            margin: 10px 0;
            padding: 12px;
            border-left: 5px solid #1e3c72;
            border-radius: 6px;
        }

        footer {
            margin-top: 50px;
            background: #1e3c72;
            color: white;
            text-align: center;
            padding: 15px;
        }
    </style>
</head>

<body>

    <header>
        <h1>Hoja de Vida del Personaje</h1>
        <p>Personaje basado en el libro <strong>Tangerine</strong></p>
    </header>

    <div class="container">

        <!-- FOTO -->
        <div class="foto">
            <img src="https://via.placeholder.com/180" alt="Foto del personaje">
            <h2>Paul Fisher</h2>
            <p><em>Personaje principal del libro Tangerine</em></p>
        </div>

        <!-- DATOS -->
        <h2>Datos y Características</h2>
        <div class="datos-grid">
            <div class="dato"><strong>Edad:</strong> 12 años</div>
            <div class="dato"><strong>Residencia:</strong> Tangerine, Florida</div>
            <div class="dato"><strong>Ocupación:</strong> Estudiante</div>
            <div class="dato"><strong>Rasgo distintivo:</strong> Problemas de visión</div>
        </div>

        <!-- PERFIL -->
        <h2>Perfil</h2>
        <p>
            Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus sit amet nisi non orci feugiat interdum. 
            Donec at sapien quis ipsum lacinia ultrices. Sed suscipit, nunc a laoreet gravida, ex lectus dictum erat, 
            non vulputate massa orci nec velit. Mauris vel nisl a justo aliquet posuere.
        </p>

        <!-- EXPERIENCIA -->
        <h2>Experiencia</h2>
        <ul class="lista">
            <li><strong>Jugador de fútbol escolar:</strong> Demuestra habilidad, disciplina y trabajo en equipo.</li>
            <li><strong>Adaptación a un nuevo entorno:</strong> Enfrentó incendios, tormentas y cambios sociales.</li>
            <li><strong>Investigador personal:</strong> Descubrió secretos familiares y recuerdos perdidos.</li>
        </ul>

        <!-- HABILIDADES -->
        <h2>Habilidades Extras</h2>
        <ul class="lista">
            <li><strong>Perseverancia:</strong> Sigue adelante pese a los obstáculos.</li>
            <li><strong>Observación:</strong> Nota detalles importantes.</li>
            <li><strong>Trabajo en equipo:</strong> Cooperación y liderazgo.</li>
            <li><strong>Coraje:</strong> Enfrenta la verdad y toma decisiones difíciles.</li>
        </ul>

    </div>

   

</body>
</html>
