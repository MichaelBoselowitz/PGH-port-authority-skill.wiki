Welcome to the PGH-port-authority-skill wiki!

The software wraps the Pittsburgh Port Authority BusTime API in an intuitively designed conversation. 

## APIs used
http://truetime.portauthority.org/bustime/apidoc/v1/DeveloperAPIGuide.pdf

## Deployment

### S3 Audio

In order to function, the PPAA skill requires three audio files to be available via AWS S3:

https://s3.amazonaws.com/maya-audio/ppa_welcome.mp3
https://s3.amazonaws.com/maya-audio/ppa_failure.mp3
https://s3.amazonaws.com/maya-audio/ppa_success.mp3 If these are not available, contact the skill’s author.

### AWS Lambda

AWS Lambda is a serverless compute service that runs your code in response to events and automatically manages the underlying compute resources for you. The source code for an Alexa Skill is deployed to Lambda after you create an AWS Lambda function for a custom skill. After the AWS Lambda function is deployed and linked to the ASK skill, you can view the logs here in Lambda.

### Alexa Skills Kit

Configuring the ASK skill primarily occurs in the Amazon Developer’s Console for ASK. Here you define and test the interaction model and configuration of the skill. When it is ready for prime time, this is where the controls reside for publishing the skill.

Interaction Model The files needed to configure the interaction model reside in:

/main/com/maya/portAuthority/speechAssets, and
/main/com/maya/portAuthority/speechAssets/customSlotTypes you can copy and paste the relevant information from those files and paste into the appropriate fields in the Developer Console:
Intent Schema
Custom Slot Type: LIST_OF_BUS_ROUTES
Custom Slot Type: LIST_OF_DIRECTIONS
Customer Slot Type: LIST_OF_STOPS
Sample Utterances