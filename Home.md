Welcome to the Adobe-IO-Alexa wiki!

Here are the high level steps...

Step:1
Login to your Alexa Account

Step 2: 
Configure Alexa to create a new skill. Give a Name say "Adobe Target" and Invocation Name "target"

Step 3: 
Configure the Interaction Model 

Built-in Intents
````Built-in Intents
{
    "intents": [
        {
            "intent": "AMAZON.PauseIntent"
        },
        {
            "intent": "AMAZON.ResumeIntent"
        },
       {
            "intent": "fetchreport"
        },
      {
            "intent": "tablet"
        },
      {
            "intent": "mobile"
        },
      {
            "intent": "laptop"
        }
    
    ]
}
````
Next Create Custom Slot Types and slot offers as under

   1) Tablet

   2) Mobile

   3) Laptop

Edit Sample Utterances as below
"fetchreport to fetch offer"
"Tablet: what is the offer on tablet"
"Mobile: what is the offer on mobile"
"Laptop: what is the offer on laptop"

Step 4: 
Configuration - Select HTTPS and North America in the configuration

Step 5: 
We are using APIGEE to convert a post request to a get. The APIGEE code is in the repository. Configure APIGEE and IBM OpenWhisk (Step 8), before the next step. 

Set URL to https://{yourservername}-prod.apigee.net/get2posttransform

Step 6:
SSL Certificate
Select the option "My development endpoint is a sub-domain of a domain that has a wildcard certificate from a certificate authority"

Step 7:
1)  Enter ‘to fetch offers’ in Text field and click Ask Adobe target
2)  Enter  ‘what is the offer on tablet’ in Text field and click Ask Adobe target
3)  Enter  ‘what is the offer on mobile in Text field and click Ask Adobe target
4)  Enter  ‘what is the offer on laptop’ in Text field and click Ask Adobe target

Step 8: We will be using IBM OpenWhisk and the code is in the repository. Configure your OpenWhisk environment accordingly
