 <?php 
 error_reporting(E_ERROR | E_PARSE);

defined('BASEPATH') OR exit('No direct script access allowed');

class Utilities extends CI_Controller {

	function __construct()
	{
		parent::__construct(); 

		$this->load->helper('url');  

	 
		$this->load->model('Category_model');
		$this->load->model('UserLogin_model');  
		$this->load->model('StudentList_model');  

		//$this->load->library("session"); 
	}


	public function index()
	{
	}	
	
	public function get_category()
	{
		$data['results'] = $this->Category_model->get_category(); 
		
		echo json_encode($data);
		
 		exit;
	}

 	public function GetUserBooks()
	{
			 
		if($this->session->userdata('email')){
		$useremail = $this->session->userdata('email');
		$userid = $this->session->userdata('studentid');
		 
		 $data['results'] = $this->UserLogin_model->get_Books($userid); 

      echo json_encode($data);

        exit;
		}
	}
	 public function ForupPassword($email)
	 {
		 $email = $this->session->userdata['forgetemail'];
		$data = array(
               'password' => $this->input->post('password')
            );
		$result = $this->StudentList_model->update_student($email,$data);
		
		echo json_encode($result);
		exit;
	 }
	 
}
?>