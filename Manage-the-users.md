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
If you need to use MD5 encryption, add this just above the $output row:
```
	$crud->callback_before_insert(array($this,'use_md5_password'));
```
and after the users() function:
```
function encrypt_password_callback($post_array) {
	$post_array['password'] = md5($post_array['password']);
	return $post_array;
}  
```
If you change the password you can use the callback_before_update() function but you have to check if the password is really changed THEN convert it to md5, because you should double-md5 the password and this is not good. Your concern :)