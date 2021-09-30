## La seguridad es importante
El software facase tiene los siguinte niveles se seguridad:

### Seguridad en el ingreso

```sh

public function	index(){
 if(isset($this->session->userdata['logged_in'])){
     $data['ordenador']=$this->ordenador_model->ordenador(1)->row_array();
     $data['title']="Lista de ordenadores";
     $this->load->view('template/page_header');
     $this->load->view('ordenador_record',$data);
     $this->load->view('template/page_footer');
   }else{
     $this->load->view('template/page_header.php');
     $this->load->view('login_form');
     $this->load->view('template/page_footer.php');
   }
}

 ```
