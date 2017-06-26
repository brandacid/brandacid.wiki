Custom reg page

```
<!DOCTYPE HTML>

<html>



<head>

<meta http-equiv="Content-Type" content="text/html; charset=utf-8">

<title>AlphaGraphics Print Registration Form</title>

<link rel="stylesheet" href="registration.css">

</head>



<body>



    <header class="body">

    </header>



    <section class="body">

    <p><img src="logo.png"></p>

    <p>Registration</p>

    

    <form name="registration" method="post" action="index.php">

        

    <label>First Name</label>

    <input name="firstname" placeholder="Type First Name Here">

    

    <label>Last Name</label>

    <input name="lastname" placeholder="Type Last Name Here">

            

    <label>Email</label>

    <input name="email" type="email" placeholder="Type Here">

    

    <label>Password</label>

    <input name="password" type="password" placeholder="Password">

            

    <label>Department</label>

    <select name="department">

  <option value="Department1">Department 1</option>

  <option value="Department2">Department 2</option>

</select>

<br /><br />

            

    <input type="submit" name="submit" value="Submit">

    

        

</form>



<?php

if (isset($_POST['submit'])) {

    

ini_set('soap.wsdl_cache_enabled', 0);

ini_set('soap.wsdl_cache_ttl', 900);

ini_set('default_socket_timeout', 15);



$opts = array(

    'ssl' => array(

        'ciphers' => 'RC4-SHA',

        'verify_peer' => false,

        'verify_peer_name' => false

    )

);



$params = array(

        'username'=>'the api user email',

        'password'=>'the api user password',

        'firstName'=>$_POST['firstname'],

        'lastName'=>$_POST['firstname'],

        'email'=>$_POST['email'],

        'userPassword'=>$_POST['password'],

        'externalId'=>'externalId',

        'assignedToStoreId'=>StoreId,

    );



$wsdl = 'https://usXXX.agstorefront.com/uStoreWSAPI/UserWS.asmx?WSDL';



$options = array(

		'uri'=>'http://schemas.xmlsoap.org/soap/envelope/',

		'style'=>SOAP_RPC,

		'use'=>SOAP_ENCODED,

		'verifypeer' => false,

		'verifyhost' => false,

		'soap_version'=>SOAP_1_1,

		'cache_wsdl'=>WSDL_CACHE_NONE,

		'connection_timeout'=>180,

		'trace'=>1,

		'encoding'=>'UTF-8',

		'exceptions'=>1,

		'stream_context' => stream_context_create($opts)

	);



try

{

   $client = new SoapClient($wsdl, $options);

   $response = $client->AddUserInStore($params);

   $AddUserArray = (array)$response;

}



catch (Exception $e)

{

   echo "Error!";

   echo $e -> getMessage ();

   echo 'Last response: '. $client->__getLastResponse();

}



var_dump($AddUserArray);



$UserId = $AddUserArray['AddUserInStoreResult'];



echo '<p>UserId = ' . $UserId . '</p>';



if ($_POST['department'] == 'Customer Success') {$UserGroupId = 11118;}

if ($_POST['department'] == 'Engineering') {$UserGroupId = 11119;}

if ($_POST['department'] == 'Executive Staff') {$UserGroupId = 11120;}

if ($_POST['department'] == 'HR') {$UserGroupId = 11121;}

if ($_POST['department'] == 'Finance') {$UserGroupId = 11131;}

if ($_POST['department'] == 'Legal') {$UserGroupId = 11132;}

if ($_POST['department'] == 'IT') {$UserGroupId = 11133;}

if ($_POST['department'] == 'Business Apps') {$UserGroupId = 11122;}

if ($_POST['department'] == 'Marketing') {$UserGroupId = 11123;}

if ($_POST['department'] == 'Global Sales') {$UserGroupId = 11124;}

if ($_POST['department'] == 'Sales - Americas') {$UserGroupId = 11125;}



$wsdl2 = 'https://usXXX.agstorefront.com/uStoreWSAPI/UserGroupWS.asmx?WSDL';



$params2 = array(

        'username'=>'apiUserEmail',

        'password'=>'apiUserPassword',

        'userId'=>$UserId,

        'userGroupId'=>$UserGroupId

    );



try

{

   $client = new SoapClient($wsdl2, $options);

   $response = $client->AddUserToGroup($params2);

   $AddUserToGroupArray = (array)$response;

}



catch (Exception $e)

{

   echo "Error!";

   echo $e -> getMessage ();

   echo 'Last response: '. $client->__getLastResponse();

}



finally {

echo '<p>Registration for ' . $_POST['email'] . ' was successful, ' . $_POST['firstname'] . '. Please proceed to the <a href="uStoreLoginURL">login page</a> to order.</p> 



<p>Thank you.</p>';

}



die;



 }

 

?>

    </section>



    <footer class="body">

    </footer>



</body>



</html>
```