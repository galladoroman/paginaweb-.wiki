<!DOCTYPE html>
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
			<a href="index1.html">
				<img class="fade" src="img/bextlan-logo.jpg" width="400" />
			</a>		
		</h1>
		<nav>
			<ul>
				<li><a href="index1.html">Inicio</a></li>	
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
	    font-family: "pecitamedium";
    src: url("../fonts/pecita-webfont.eot");
    src: url("../fonts/pecita-webfont.eot?#iefix") format("embedded-opentype"),
         url("../fonts/pecita-webfont.woff2") format("woff2"),
         url("../fonts/pecita-webfont.woff") format("woff"),
         url("../fonts/pecita-webfont.ttf") format("truetype"),
         url("../fonts/pecita-webfont.svg#pecitamedium") format("svg");
    font-weight: normal;
    font-style: normal;

}

body {
	
	background: url(../img/fondo.jpg);
	color:#FFF;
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
	text-align:center;
}

img, video{
	max-width: 100%;
}

header, section#contenido, footer{
	background: url(../img/fondo-interno.jpg);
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
	font-family: "pecitamedium","calibri",arial,helvetica;
	font-size: 1.0em;
	padding: 0.1em;
	-ms-transition: all 0.5s ease-in;
	-moz-transition: all 0.5s ease-in;
	-o-transition: all 0.5s ease-in;
	-webkit-transition: all 0.5s ease-in;
	transition: all 0.5s ease-in;
}

nav a:hover{
	background: #212121;
	border: 0.1em dashed #f60;
	border-radius: 0 0.5em 0 0.5em;
	color:#AAA;
	-ms-transition: all 0.5s ease-out;
	-moz-transition: all 0.5s ease-out;
	-o-transition: all 0.5s ease-out;
	-webkit-transition: all 0.5s ease-out;
	transition: all 0.5s ease-out;
}

section#principal, aside{
	background: #1e6381;
	border-radius: 0.5em;
	display: inline-block;
	margin: 0 auto;	
	max-width: 100%;
	padding: 0,25em;
	vertical-align: top;
	width: 65%;
}

article#galeria-inicio{
	border-radius: 0.5em;
	margin: 0.5em;
	padding: 0.5em;
	text-align: left;
	width: 955;
}

aside{
	width: 30%;
}

aside img{
	border-radius: 0.5em;
}

footer{
	color: #000;
	font-size: 0.85em;
	padding: 0.75em 0
	}

.fade{
	-ms-transition: all 0.5s ease-in;
	-moz-transition: all 0.5s ease-in;
	-o-transition: all 0.5s ease-in;
	-webkit-transition: all 0.5s ease-in;
	transition: all 0.5s ease-in;
	opacity: 1;
	filter: alpha(opacity=10);
}

.fade:over{
	-ms-transition: all 0.5s ease-out;
	-moz-transition: all 0.5s ease-out;
	-o-transition: all 0.5s ease-out;
	-webkit-transition: all 0.5s ease-out;
	transition: all 0.5s ease-out;
	opacity: 0.2;
	filter: alpha(opacity=0.7);
}
@media(min-width: 1081px){
	header h1{
		text-align: left;
		width:35%;
	}

	nav{
		text-align: right;
		width:60%;
	}
}

@media(max-width: 1080px){
	nav li{
		font-style: 1.3em;
	}

	article#galeria-inicio{
		width:90%;
	}

@media(max-width: 800px){
	nav li{
		font-style: 0.95em;
	}

	article#galeria-inicio{
		width:88%;
	}

@media(max-width: 600px){
	nav li{
		display: inline-block;
		margin: 0px;
		width: 98%;
	}

	section#principal{
		margin-bottom: 0.2em;
	}

	section#principal, aside{
		display: block;
		width:95%;
	}


	aside{
		width:20%;
	}
}