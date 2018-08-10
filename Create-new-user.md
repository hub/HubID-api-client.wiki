<dl>
  <dt>Create new user<dt>
  <dd>
  
    $response = hubid()->request('post', '/user', [
      'first' => 'First name',
      'last' => 'Last name',
      'email' => 'test@hubculture.com',
      'password' => 'yourpassword',
      'mobile' => 'XXXXXXXXXXXX',
    ]);
    $user = $response->getContent();
    $status = $user['status']; // whether registration is successful (true/false)
    $token = $user['data']['token']; // token
    $user_id = $user['data']['user_id']; // ID  </dd>
</dl>

[What is the function of hubid()?](https://github.com/hub/APIHubID/wiki/hubid())