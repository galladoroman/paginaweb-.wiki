<html lang="es">
<head>
	<title>Página de Àngela</title>
	<meta charset = "utf-8"/>
	<meta name = "descripcion" content="Bienvenidos a la página de Àngela"/>
	<meta name = "viewport" content="width=device-width, inicial-scale=1"/>
	<link rel = "shortcut icon" type="image/x-icon" href="favicon.ico"/>
	<link rel = "author" type = "text/plain" href="humans.txt"/>
	<link rel = "stylesheet" type="text/css" href="css/estilos.css"/>
</head>

<body>
	<header>
		<h1>
			<a href="index.html">
				<img class="fade" src="img/bextlan-logo.jpg" width="50" />
			</a>		
		</h1>
		<nav>
			<ul>
				<li><a href="index.html">Inicio</a></li>	
				<li><a href="acerca.html">Acerca</a></li>	
				<li><a href="servicios.html">Servicios</a></li>	
				<li><a href="trabajos.html">Trabajos</a></li>	
				<li><a href="contacto.html">Contacto</a></li>	
			</ul>		
		</nav>
	</header>
	<section id="contenido">
		<section id= "principal">
			<article id="galeria-inicio">
				<h1>Aquí habrá una galería con JQuery</h1>
			</article>
		</section>		
		<aside>
			Widgets Sociales
		</aside>
	</section>
	<footer>
		
		Aprendiendo HTML5. CSS3, JQuery y Responsive Web Design con <a rel="author" href="http://twitter.com/bextlan" target="_blank">@bextlan</a>
	</footer>

</body>	

</html>

CSS



*{
	border:0;
	margin:0;
	padding:o;
}

article,figcaption,figure,footer,header,hgroup,nav,section{
	display:block;
}


@font-face {
	font-family: arial,helvetica;
	font-weight: normal;
	font-style: normal
}

body {
	
	background: #212121 url(../img/fondo.jpg);
	color:#F00;
	font-family: arial,helvetica, verdana;
	font-size: 1em;
	
}

a{
	color:#57ABB8;
	font-weight: bold;
	text-decoration: none;
}

a:hover{
	color: #f60;
}

figcaption{
	font-size: 0.85em;
	padding: 0,25em;
	text-align: center;
}

img, video{
	max-width: 100%;
}

header, section#contenido, footer{
	background: #FFF url(../img/fondo-interno.jpg);
	margin: 0 auto;
	max-width: 90%;
	text-align: center;
}

header h1, nav{
	display:inline-block;
	max-width=100%;
	vertical-align: middle;
}

nav ul{
	list-style: none;
}

nav li{
	display: inline-block;	
	padding: 0.1em;
	vertical-align: top;
}

nav a{
	background: #FFF;
	border: 0.1em solid #57ABB8;
	border-radius: 0.25em;
	color: #f60;
	display: block;
	font-family: arial,helvetica;
	font-size: 1.0em;
	padding: 0.2em;
}