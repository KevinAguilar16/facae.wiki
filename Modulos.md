## Institución
El módulo de institución permite definir el nombre de la institución o empresa donde el sistemas va a ser instalado.

> Arquitectura

  - Controlador(Institucion.php)
  - Modelo (Institucion_modelo.php)
  - Vista (modelo_record.php, modelo_list.php, modelo_form.php, modelo_edit.php)

> Base de datos

 - idinstitucion
 - nombre

## Unidad 
Todas las instituciones estan constituidas de algunas unidades funcionales, ejemplo laas universidades tiene como unidades las facultades.
- idinstitucion
- idunidad
- nombre
## Departamento
Cada unidad de una empresa puede tener varios departamentos, por ejemplo la Facultad de Tecnología de la Información, tiene como departamento secretaria, cordinación, y otros.
- idunidad
- iddepartamento
- nombre

## Ordenador 
Este módulo permite conocer en que comutador esta guardado los pdf  
- idordenador
- nombre
## Directorio
Este modulo permite guarda la ruta donde tenermos guardado los pdf, cada directorio pertenece a un ordenador
- idordenador
- iddirectorio
- nombre
- ruta
## Documento
Este módulo permite ingresar, actualizar y eliminar la información acerca de un documento, cada uno de los registros creados tiene como soporte un archivo en PDF, el nombre del archivo PDF debe estar registrado.


>Datos
- iddocumento
- fechaelaboracion
- fechaentrerecep
- asunto
- archivopdf
## Remitente
