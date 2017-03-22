# How to use SMS- Email Component 
First you need to get the Component Running you can achieve that by following the points below:

* open the command prompt or your terminal.

* navigate to the root of your project directory.

* Update the composer using the following command:

           composer update

* Generate App key using the following command:

           php artisan key:generate

* Finally run the following command:

           php artisan serve
 
Test out sending emails. After you click [Send] there should be no delay before you see the Success message.

Still, you can wait forever for the email and it will never arrive.

Why?

Because there’s no process running in the background, watching for and handling items arriving in the queue.

* Running queue:work   

To process the next item on the queue, we can manually run artisan’s queue:work command.

This command will do nothing if the queue is empty. But if there’s an item on the queue it will fetch the item and attempt to execute it.   

           php artisan queue:work   
 
Open the browser and type http://your_host:8000/mailapp you should be able to play around with the User interface of the component.
         
## Sending Mail 
The component allows you to store your e-mail messages in views. For example, to organize your e-mails, you could create an emails directory within your resources/views directory:

To send a message, use the send method on the Mail facade. The send method accepts three arguments. First, the name of a view that contains the e-mail message. Secondly, an array of data you wish to pass to the view. Lastly, a Closure callback which receives a message instance, allowing you to customize the recipients, subject, and other aspects of the mail message:

Below is the code snippet that actually sends the email.

       public function sendmail(MailFormValidationRequest $request)
               {
                 if($request->has('message') && ($request->has('email')))
                        {
                            $body=['message'=>$request->message];
                             Mail::send('mail.newemail', ['body'=>$body] , function($message) use ($request)
                               {
                                   $message->to($request->email)->from('b.mmuffy@gmail.com','UNISA MAIL')->subject($request->subject);
                                });
                      Session::flash('flashmessage', 'Email sent successfuly.');
                       return redirect('mail');
                  }
                }
# Basic SMS sending 
Simple SMS operates in much of the same way as the Mail service. If you are familiar with this then SMS should feel like home. The most basic way to send a SMS is to use the following:

       public function sendsms (MailFormValidationRequest $request)
              {
                  If ($request->has ('text') && ($request->has('to')))
              {
                $to   = $request->to;
                $from = $request->from;
                $text = $request->text;

                $nexmo = app ('Nexmo\Client');
                $nexmo->message()->send([
                'to'   =>$to,
                'from' =>$from,
                'text' =>$text
 
                               ]);
            Session::flash ('flashmessage', 'Sms sent successfuly.');
            return redirect('sms');
              }
               }

In the config/nexmo directory, If you're using API credentials, change these settings. Get your credentials from https://dashboard.nexmo.com | 'Settings'.

API Credentials

     'api_key' => '7d57******',

     'api_secret' => 'eb5***********68a',
