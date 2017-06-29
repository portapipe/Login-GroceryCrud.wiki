```
public function users()
{
	$crud = new grocery_CRUD();
	$crud->set_table('crud_users');
	$crud->set_subject('Users');
	$crud->required_fields('username','password');
	$crud->columns('username','password','permissions');
	$crud->change_field_type('password', 'password');
	$crud->unset_read()->unset_export()->unset_print();
	$output = $crud->render();
	$this->_example_output($output);
	//or if you don't use the _example_output() function you can comment above and uncomment below
	//$this->load->view('admin_page.php',$output);  
}
```