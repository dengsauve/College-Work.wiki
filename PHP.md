# Introduction

This class follows the same track as Rails and .NET Core right now, developing a web application that makes a market place and information center.

## Basic User Registration
###### Notes on 11-14 Class (Registration)

1. Need to grab username, email, password, and password confirm from client.
    1. Using `mysqli_real_escape_string` sanitation of course.
2. Check
    1. username exists and is unique
    2. email is indeed an email address
    3. password and password confirm match, and that they are of valid password format.
3. Encrypt user password for insertion to db `$ePassword = password_hash( $password, PASSWORD_DEFAULT );`
4. Add user to db
    1. `insert into users (id, email, name, password) values ('null', '$email', '$name', '$ePassword');`
    2. Execute query
    3. Check success:
        `if( $result->num_rows == 0 )// This ensures no previous records were affected.`
5. If the query is successful, set the `$_SESSSION["var"]` variables (cookies) for username and email.
6. Redirect to Home page, or wherever.

## Ending a User Session
###### Notes on 11-15 Lecture

1. Create `logout.php`
2. Enter the Following (n.b. login.php can be substituted.)

##### logout.php

    <?php
      session_start();
      session_destroy;
      header( "Location: /login.php" );
    ?>

3. Create as a link on web page.

## Checking for a logged in user

1. Use `isset($_SESSION['yourVarHere'])` to check if a session variable (cookie) has been set.
    1. This returns a boolean on whether or not a value exists.
2. Use this check for logic on making login/logout buttons appear.

## Emailing with PHP

    <?php

      $to = "dengsauve@yahoo.com";
      $subject = "Test Email";
      $message = "Hello Dennis";
      // The name and email address need to be separated to avoid the spam folder.
      $headers = "From: PHPprod <phpprod@dennissauve.com>\r\n";
      // add a blind carbon copy
      $headers .= "BCC: dave.jones@SCC.SPOKANE.EDU\r\n";

      $sent = mail( $to, $subject, $message, $headers );
      echo "Mail was sent: $sent";

    ?>

###### Some notes on PHP Emailing

1. Just because a "1" code was returned doesn't mean the email will reach the destination.
2. All headers must have a \r\n return newline at the end. This is part of SMTP (Simple Mail Transfer Protocol).

## Creating an Email Address on DreamHost

1. Go to Mail > Manage Email from Dashboard
2. Choose your domain and click 'Create New Email Address'
3. Give it a name.
4. Generate new login (uname + pwd)
5. Leave the rest as defaults and click 'Create Address'

## Sending an email from a link on the page

###### Notes from 11-16 Lecture

    <?php
      session_start();

      include 'templates/functions.php'
      $db = db_connect();

      // Grab restaurant id
      $id = mysqli_real_escape_string( $db, $\_GET["id"] );

      // Grab restaurant information
      $sql = "select * from restaurants where id=$id";
      $result = $db->query($sql);
      list($all, $variables) = $result->fetch_row();

      // Grab users that are subscribed to newsletter
      $sql = "select * from users where newsletter=1";
      $result = $db->query($sql);

      // Iterate through all results to email.
      while( list($user, $variables) = $result->fetch_row() ){

        // Heredoc for large message
        $message =<<<END_OF_MESSAGE
          Hello $username,
          Here is the latest blog for your entertainment.

          $name
          Located At: $Location
          ...
          $last_variable

        END_OF_MESSAGE

        $to = $user_email;
        $subject = "New Restaurant: $name";
        $headers = "From: info@phpdev.repeateats.com\r\n";
        $headers .= "BBC: dave.jones@SCC.SPOKANE.EDU";

        // Send the email to user
        $sent = mail($to, $subject, $message, $headers);
      }

      // Redirect back to restaurant page
      ob_end_clean()
      header("Location:/restaurant.php?id=$id");
    ?>

The above is a simple and effective way to send emails with a large message.
