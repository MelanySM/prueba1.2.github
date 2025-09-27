# prueba1.2.github
imagenes en carrusel
<!DOCTYPE html>
<html lang="es">
    <head>
        <meta charset="utf-8">
        <meta name="description" content="Ejemplo de HTML">
           <title> Este texto es el titulo del documento</title>
        <link rel="stylesheet" href="miestilo3.css">
    </head>
        <body>
            <div class="contenedor">
                <div class="tarjeta" id="imagen2"> <h3>imagen5</h3></div>
                <div class="tarjeta" id="imagen3"> <h3>imagen3</h3></div>
                <div class="tarjeta" id="imagen4"> <h3>imagen1</h3></div>
                <div class="tarjeta" id="imagen5"> <h3>imagen2</h3></div>
                <div class="tarjeta" id="imagen6"> <h3>imagen4</h3></div>
            </div>
        </body>
</html>
body{
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: black;
}
.contenedor{
    perspective: 250px;
    width: 300px;
    height: 150px;
    position: relative;
}
.tarjeta{
    width: 50px;
    height: 100px;
    background-color: rgb(19, 32, 104);
    font-size: 40px;
    position: absolute;
    top: 35px;
    left: 125px;
    border-radius: 9px;
    text-align: center;
    cursor: pointer;
    animation: Carrusel 10s linear infinite;
}
@keyframes Carrusel{
    from{
        transform: rotateY(360deg)
translateZ(100px);
        z-index: 10;
        opacity: 09;
    }
    50%{
        z-index: -10;
        }
    to{
        transform: rotateX(0deg) translateZ(100px);
    }
}
#imagen6{
    background-image: 
url(tarjeta/imagen1.jpg);
    background-size: cover;
    background-position: center;
    animation-delay: -1s;
}
#imagen1:hover{
    box-shadow: 0px 0px 10px rgb(74, 152, 241);
}
#imagen2{
    background-image: 
url(tarjeta/imagen2.jpg);
    background-size: cover;
    background-position: center;
    animation-delay: -3s;
}
#imagen2:hover{
    box-shadow: 0px 0px 10px rgb(74, 152, 241);
}

#imagen3{
    background-image: 
url(tarjeta/imagen3.jpg);
    background-size: cover;
    background-position: center;
    animation-delay: -5s;
}
#imagen3:hover{
    box-shadow: 0px 0px 10px rgb(74, 152, 241);
}

#imagen4{
    background-image: 
url(tarjeta/imagen4.jpg);
    background-size: cover;
    background-position: center;
    animation-delay: -7s;
}
#imagen4:hover{
    box-shadow: 0px 0px 10px rgb(74, 152, 241);
}

#imagen5{
    background-image: 
url(tarjeta/imagen5.jpg);
    background-size: cover;
    background-position: center;
    animation-delay: -9s;
}
#imagen5:hover{
    box-shadow: 0px 0px 10px rgb(74, 152, 241);
}
.tarjeta h3{
    color:rgb(0, 4, 255);
    font-size: 5px;
    font-family: 'Franklin Gothic Medium', 'Arial Narrow', Arial, sans-serif;
    margin-top: 70px;
    background-color: black;
}
