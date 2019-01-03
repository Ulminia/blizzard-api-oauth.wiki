USE AT OWN RISK

OK so you include the api
you direct the user to login
your script must then do the following
set a state as a $_GET request
i use login2 like so
[source,php]
----
$extra = array('state' => 'login2');
----
then request your token
[source,php]
----
$bob = $api->getAccessToken($api->baseurl[$api->region]['TOKEN_ENDPOINT'], 'client_credentials', $parameters);
----
this gets your token
then set it and the type
[source,php]
----
$api->setAccessToken($bob['access_token']);
$api->setAccessTokenType(1);
----
then create your auth url
and redirect like so
[source,php]
----
$auth_url = $api2->getAuthenticationUrl($api->baseurl[$api->region]['AUTHORIZATION_ENDPOINT'], $api->redirect_uri,$extra);
header('Location: ' . $auth_url);
----
after the user is redirected you need a code like to to get user info somewhere
[source,php]
----
if ($_GET['state'] == 'login2')
{
set your peramiters for the token
    $params = array('code' => $_GET['code'], 'auth_flow' => 'auth_code', 'redirect_uri' => $api->redirect_uri, 'state' => 'login2');
call the token
    $response = $api->getAccessToken($api->baseurl[$api->region]['TOKEN_ENDPOINT'], 'authorization_code', $params);
set it
    $api->setAccessToken($response['access_token']);
call the user info
    $res = $api->fetch('account');

}
----