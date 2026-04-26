names:
May Hadadi 315115261
Asaf Hacmon 208393074

To run the project we need to upload the jars of manager and worker to a predetermined bucket (in our case:315115261208393074b) in S3.
We guide the ec2 instance to the jars using a script and this way we can tell the ec2 instance what to do.
To start the program we need to enter this command in the terminal:
java -jar yourjar.jar inputFileName outputFileName n [terminate] (terminate is optional)

The flow of the program is like so:
We activate the local application which connects to the aws to start the manager and send it the input file with other important arguments it needs.
The local app sends a message via the sqs to alert the manager.

The manager:
The manager is composed of 4 elements.
The manager itself - the manager starts the sort manager.
the managers core function is the function that accepts new customers, it initializes all the necessary information and creates a task for the morker (thread) to run. 

The morker:
The morker is a thread that starts new workers based on the information it has and starts sending requests from the input file to the workers.
the morkers exist in a thread pool and they get requests submitted from the manager

The sort manager:
The sort manager is a thread that gets messages from the workers about finished requests and sorts the outputs of the workers.
the sort manager also starts the summary manager once it got the last finished request from a certain local application.

The summary manager:
The summary manager is a thread that is responsible for creating the summary files and creates a new queue to send the summary file to the local application.
after it sends the summary file it deletes the local app and all of its information from the manager databases and updates necessary information.


The worker:
The worker uses pdfbox to process pdf url's.

The aws:
class that helps us connect to S3 and manipulate ec2's, sqs's and the S3.

We tried to run the program with more than one local application and terminated properly.

ami used: ami-00e95a9222311e8ed
computer used: T2_NANO
time it took to procces input-sample-1 : approx. 3 minutes

We useed low performance EC2 assuming that in real life scenarios we will be able to create more than 9 instances.


