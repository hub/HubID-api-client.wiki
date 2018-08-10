<dl>
  <dt>Authorization</dt>
  <dd>
  
    hubid()->auth(['email' => 'test@hubculture.com', 'password' => 'mypass']);
  </dd>
  <dd>
    After authorization, the token data will be stored in the cookie, so you only need to be authorized once. The lifetime of the token will also be automatically renewed.
  </dd>
</dl>

[What is the function of hubid()?](https://github.com/hub/APIHubID/wiki/hubid())