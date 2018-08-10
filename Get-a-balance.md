<dl>
  <dt>We pass authorization (if necessary)</dt>
  <dd>
  
    hubid()->auth(['email' => 'test@hubculture.com', 'password' => 'mypass']);
  </dd>
  <dt>Get a balance<dt>
  <dd>
  
    $response = hubid()->request('get', '/balance')->getContent();
    var_dump($response);
  </dd>
</dl>

[What is the function of hubid()?](https://github.com/hub/APIHubID/wiki/hubid())