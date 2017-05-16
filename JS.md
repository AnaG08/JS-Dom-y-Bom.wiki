
var jsonText = '{"estudiantes_notas":['+
'{"codigo":"3432-1", "nombre":"Camilo Gomez", "Nota":"4.5", "email":"camilogoomez.@hotmail.com"},'+
'{"codigo":"3432-28", "nombre":"Ivana Lopez", "Nota":"3.8", "email":"ivanalo.@hotmail.com"},'+
'{"codigo":"3432-26", "nombre":"Maria Martinez", "Nota":"3.5", "email":"mamartin.@hotmail.com"},'+
'{"codigo":"3432-38", "nombre":"Pedro Gutierrez", "Nota":"2.8", "email":"pedrosony.@hotmail.com"},'+
'{"codigo":"2832-17", "nombre":"Elisa Ramirez", "Nota":"3.4", "email":"elisaram.@hotmail.com"},'+
'{"codigo":"2175-29", "nombre":"Dayana Selva", "Nota":"2.0", "email":"sayanasex.@hotmail.com"},'+
'{"codigo":"3432-37", "nombre":"Marcela Matias", "Nota":"1.5", "email":"marmata.@hotmail.com"},'+
'{"codigo":"1975-11", "nombre":"Javier Albarracin", "Nota":"2.5", "email":"javiaalbarren.@hotmail.com"},'+
'{"codigo":"4532-23", "nombre":"Francisco Mateus", "Nota":"5.0", "email":"farncismat.@hotmail.com"},'+
'{"codigo":"3432-332", "nombre":"Paola Solano", "Nota":"4.0", "email":"palasolano.@hotmail.com"}'+']}';


//FUNCION MOSTRAR TODOS

  var jsOBJ = JSON.parse(jsonText);
  function leerJSON(json){
    var out ="Notas de Estudiantes";
    var i;
    for(i=0;i<json.estudiantes_notas.length;i++){
      out+="codigo:"+json.estudiantes_notas[i].codigo+"-"+"nombre:"+json.estudiantes_notas[i].nombre+"-"+
      "Nota:"+json.estudiantes_notas[i].Nota+"-"+"email:"+json.estudiantes_notas[i].email;

    }
    document.getElementById("estudiantes_notas").innerHTML= alert(out);
    }

    //FUNCION NOTA MAYOR

var jsOBJ = JSON.parse(jsonText);

    function calcularNotaMayor(json) {
    var noalt = "-----------Nota Mayor-----------";
    var notaMayor = jsOBJ.estudiantes_notas[0].Nota;
    var pos = 0;

    for (i = 0; i < jsOBJ.estudiantes_notas.length; i++) {

    if (jsOBJ.estudiantes_notas[i].Nota > notaMayor) {
    notaMayor = jsOBJ.estudiantes_notas[i].Nota;
    pos = i;
    }
    }

    document.getElementById("notaMayor").innerHTML = alert("La nota mayor la tiene el estudiante " +jsOBJ.estudiantes_notas[pos].nombre+  " con " + notaMayor);

    }

    //FUNCION CALCULAR PROOMEDIO

    var jsOBJ = JSON.parse(jsonText);

    function calcularPromedio(json) {
		var prom = "-----------Nota Promedio-----------";
		var acumulador = 0;
		for (i = 0; i < json.estudiantes_notas.length; i++) {
			acumulador += parseFloat(jsOBJ.estudiantes_notas[i].Nota);
		}

		var promedio = acumulador / json.estudiantes_notas.length;

		document.getElementById("promedio").innerHTML = alert("La nota promedio es: " + promedio);
	}

//FUNCION CALCULAR NOTA MENOR

var jsOBJ = JSON.parse(jsonText);

    function calcularNotaMenor(json) {
    var nomen = "-----------Nota Menor-----------";
    var notaMenor = jsOBJ.estudiantes_notas[0].Nota;
    var menos = 0;

    for (i = 0; i < jsOBJ.estudiantes_notas.length; i++) {

    if (jsOBJ.estudiantes_notas[i].Nota < notaMenor) {
    notaMenor = jsOBJ.estudiantes_notas[i].Nota;
    menos = i;
    }
    }

    document.getElementById("notaMenor").innerHTML = alert("La nota menor la tiene el estudiante " +jsOBJ.estudiantes_notas[menos].nombre+  " con " + notaMenor);

    }
//FUNCION CREAR estudiante

// Se crea los datos base a ser procesados en formato Texto.

var jsonText = '{"estudiantes":[]}';

var jsObj = JSON.parse(jsonText);

function generarTabla(datos, id) {
    eliminarFilasTabla(id);
    var moduloDatos = datos.estudiantes.length;
    var table = document.getElementById(id);
    for (i = 0; i < moduloDatos; i++) {
        var row = table.insertRow(i + 1);
        row.id = "row" + (i + 1);
        var k = 0;
        for (var j in datos.estudiantes[i]) {
            row.insertCell(k).innerHTML = datos.estudiantes[i][j];
            k++;
        }
    }
    return true;
}

function agregarRow(idTable, idRow, array) {
    var tableAddRow = document.getElementById(idTable);
    var row = document.getElementById(idRow);
    if (row) {
        row.parentNode.removeChild(row);
    }
    var row = tableAddRow.insertRow(1);
    row.id = idRow;
    for (i = 0; i < array.length; i++) {
        var celdaX = row.insertCell(i);
        celdaX.innerHTML = array[i];
    }
    return true;
}

function mostrarEstudiantes() {
    generarTabla(jsObj, "tablaEstudiantes");


}
function mostrarNotaMas(arg) {
    buscarMaxMin(jsObj, arg);
}
function mostrarPromedio() {
    promedioNotas();

}
function mostrarCountEstudiantesPromedio(arg) {
    countEstudiantesPromedio(arg);

}
function crearEstudiante() {

    var codigo = document.getElementById('codigo').value;
    var nombre = document.getElementById('nombre').value;
    var nota = document.getElementById('nota').value;
    jsObj.estudiantes.push(
            {"codigo": codigo, "nombre": nombre, "nota": nota}
    );
    formularioEstudiante('none');
    mostrarEstudiantes();
}
function eliminarFilasTabla(idTable) {
    var tableHeaderRowCount = 1;
    var table = document.getElementById(idTable);
    var rowCount = table.rows.length;
    for (var i = tableHeaderRowCount; i < rowCount; i++) {
        table.deleteRow(tableHeaderRowCount);
    }
}
function formularioEstudiante(display) {

    var ccodigo = jsObj.estudiantes.length;
    document.getElementById("codigo").value = ccodigo + 1;

    var ddE, ddR, ddF;

    if (display === 'block') {
        ddE = 'none';
        ddR = 'none';
        ddF = 'block';
    } else {
        ddE = 'block';
        ddR = 'block';
        ddF = 'none';
    }
    var divEstudiante = document.getElementById('divEstudiante');
    divEstudiante.setAttribute("style", "display:" + ddE);

    var divResultados = document.getElementById('divResultados');
    divResultados.setAttribute("style", "display:" + ddR);

    var divFormulario = document.getElementById('divFormulario');
    divFormulario.setAttribute("style", "display:" + ddF);
}
