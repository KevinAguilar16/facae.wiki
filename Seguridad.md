## La seguridad es importante.

El sistema de Gestión documental facae tiene los siguientes niveles de seguridad:

### Seguridad en el ingreso.
Uno de los puntos de vulnerabilidad es el acceso a los modulos con simplemente escribir en la dirección url de la ruta web del archivo controlador, ejemplo  `http://localhost/facae/index.php/persona`.

Para impedir esto es importante saber que todos los modulos ejecutan inicialmente la función index()  del archivo controlador, por ejemplo para ingresar al módulo persona se ejecuta el archivo **Persona.php**, este archivo se encuentra en el directorio controlador del proyecto. 

>Código inseguro.
```sh
public function index(){
          $data['persona']=$this->persona_model->persona(6)->row_array();
          $data['title']="Modulo de Personas";
          $this->load->view('template/page_header');            
          $this->load->view('persona_record',$data);
          $this->load->view('template/page_footer');
}
```

La estrategia a tomar es que cuando se ejecute es función, primero se verifique si se ha validado  el usuario y la contraseña, lo cual se logra verificando si una variable de session ha sido creada.

>Algoritmo.
```sh

 si se ha iniciado sesion entonce 
   
    YA SE HA VALIDADO EL USUARIO Y CONTRASEÑA POR LO QUE  INGRESA AL MODULO DE PERSONA

 sino

   NO SE HA VALIDADO EL USUARIO Y CONTRASEÑA POR LO QUE SE PIDE INGRESAR USUARIO Y CONTRASEÑ

fin
 
El código queda de la siguiente manera para el módulo de persona:
``` 


>Código seguro.
```sh
Public function index(){
 if(isset($this->session->userdata['logged_in'])){
        $data['persona']=$this->persona_model->persona(6)->row_array();
        $data['title']="Modulo de Personas";
        $this->load->view('template/page_header');
        $this->load->view('persona_record',$data);
        $this->load->view('template/page_footer');
   }else{
        $this->load->view('template/page_header.php');
        $this->load->view('login_form');
        $this->load->view('template/page_footer.php');
   }
}
```
