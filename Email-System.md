__NOTE:__ Multilingual support is not yet available in this version of the email system. This will be fixed shortly.

A few actions in Brevada will automatically send out emails. All emails are generated from templates stored in `/framework/emails` as HTML files. The directory `/framework/emails` should have the modifier `0600` to restrict public access.

To send a message, use the `Email` class. The order _between_ `build()` and `send()` does not matter.

    $result = Email::build()->setSubject('My Subject')->setBody('Hello world!')->setTo('destination@example.com')->send();
    if($result){
        echo 'It worked.';
    }

From a template:

    $result = Email::build()->setSubject('My Subject')->loadTemplate('mytemplate.html')->setTo('destination@example.com')->send();
    if($result){
        echo 'It worked.';
    }

#### When a new account is created via "Manage Logins" in corporate "Settings".
Template: `/framework/emails/corporate_new_account_password.html`

#### When a user reports a broken tablet, this message is sent to contact@brevada.com.
Template: `/framework/emails/report_broken.html`