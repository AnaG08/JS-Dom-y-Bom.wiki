<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <link href="http://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
  <link type="text/css" rel="stylesheet" href="css/materialize.min.css"  media="screen,projection"/>
  <link type="text/css" rel="stylesheet" href="css/customColors.css"  media="screen,projection"/>
  <link type="text/css" rel="stylesheet" href="css/ion.rangeSlider.css"  media="screen,projection"/>
  <link type="text/css" rel="stylesheet" href="css/ion.rangeSlider.skinFlat.css"  media="screen,projection"/>
  <link type="text/css" rel="stylesheet" href="css/index.css"  media="screen,projection"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <link rel="stylesheet" href="css/index.css">
    <script type="text/javascript" src="js/controlador.js"></script>
  <title>REGISTRO Y NOTAS ESTUDIANTES</title>
</head>

<body background="img/universidad.jpg">

  <div class="contenedor">
    <div class="card rowTitulo">
      <h1>REGISTRO Y NOTAS ESTUDIANTES</h1>
    </div>
    <div class="colFiltros">
      <form action="index.php" method="post" id="formulario">
        <div class="filtrosContenido">
          <div class="tituloFiltros">
            <h5>Realiza una búsqueda personalizada</h5>
          </div>
          <div class="filtroNombre input-field">

            <button id="op1" class="btn waves-effect waves-light" type="button" name="registro">Registrar Estudiante<i class="material-icons right"></i>
    </button>
    <br>

  <button id= "op2" class="btn waves-effect waves-light" type="button" onclick="calcularPromedio(jsOBJ)" name="promedio">Promedio de notas
            <i class="material-icons right"></i>
          </button>
          <br>
  <button class="btn waves-effect waves-light" type="button" onclick="calcularNotaMenor(jsOBJ)" name="menor">Nota menor
          <i class="material-icons right"></i>
        </button>
        <br>
  <button class="btn waves-effect waves-light" type="button"name="action" onclick="calcularNotaMayor(jsOBJ)">Nota de Mayor
        <i class="material-icons right"></i>
      </button>

            </div>

      </div>
    </form>

  </div>


      <div class="colContenido">
      <div class="tituloContenido card">
        <h5>Resultados de la búsqueda:</h5>
        <div class="divider"></div>



              <div id="divFormulario">
                  <label for="codigo">Codigo</label><br>
                  <input type="number" id="codigo" name="codigo" value="" readonly="readonly"><br>
                  <label for="nombre">Nombre y Apellido</label><br>
                  <input type="text" id="nombre" name="nombre" value=""><br>
                  <label for="nota">Nota</label><br>
                  <input type="number" id="nota" name="nota" min=0 max=5 step="any" ><br>
                  <button id="op7" class="nuevo">Guardar Estudiantes</button>
              </div>
              <div id="divEstudiante" class="seccion2" style="display: block">
                  <table id="tablaEstudiantes">
                      <tr>
                          <th>Codigo</th>
                          <th>Nombre y Apellido</th>
                          <th>Nota</th>
                      </tr>
                  </table>
              </div>
              <div id="divResultados" class="seccion3" style="display: block">
                <table id="tablaIndicadores">
                    <tr>
                        <th>Agregacion</th>
                        <th>Valor/Total</th>
                        <th>Proporcion (%)</th>
                    </tr>

                </table>

              </div>
          <div class="row ">
        <button type="button" name="todos" class="btn-flat waves-effect" onclick="leerJSON(jsOBJ)">Mostrar Todos</button>
        <button type="button" name="todos" class="btn-flat waves-effect" onclick="javascript:location.reload()">Resetear</button>
        </div>
        </div>

    </div>
  </div>

  <script type="text/javascript" src="js/jquery-3.0.0.js"></script>
  <script type="text/javascript" src="js/ion.rangeSlider.min.js"></script>
  <script type="text/javascript" src="js/materialize.min.js"></script>
  </body>
  <script>
      document.getElementById("op1").addEventListener("click", function () {
          formularioEstudiante('block');
      }, false);
      document.getElementById("op7").addEventListener("click", crearEstudiante);
      document.getElementById("op2").addEventListener("click", function(
        {calcularPromedio(jsOBJ)}
      );
      document.getElementById("op3").addEventListener("click", function () {
          mostrarNotaMas('max');
      }, false);
      document.getElementById("op4").addEventListener("click", function () {
          mostrarNotaMas('min');
      }, false);
      document.getElementById("op5").addEventListener("click", function () {
          mostrarCountEstudiantesPromedio('max');
      }, false);
      document.getElementById("op6").addEventListener("click", function () {
          mostrarCountEstudiantesPromedio('min');
      }, false);
  </script>


</html>

