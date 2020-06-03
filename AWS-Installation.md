# Installation of Ubuntu
_________________________

login to aws console

click Services

click EC2

click Instances

click Launch Instance

click Select > Ubuntu Server 18.04 LTS (HVM), SSD Volume Type - ami-0b44050b2d893d5f7 (64-bit x86) / ami-0dc231c09aef801ea (64-bit Arm)

click Next: Configure Instance Details > Add Storage > Next: Add Tags > Next: Configure Security Group > 

	click Add Rule 
	fill Port Range > 80
	change Source > Custom to Anywhere
		click Add Rule
	  	fill Port Range > 443
	  	change Source > Custom to Anywhere
	    		click Add Rule
	    		fill Port Range > 3000
	   		 change Source > Custom to Anywhere  
	
click Review and Launch

click and select Create a new key pair 
	> type a Key pair name eg: ehackify
		> click Download Key Pair 

* Save this file in your mail as backup, if lost instance will not be able to access using ssh

your Ubuntu instance is ready to install HNP server


Accessing SSH
_____________

login to AWS Console

click Services

click EC2

click Instances

click Connect


To access your instance:
    Open an SSH client. (find out how to connect using PuTTY)
    Locate your private key file (prasanthaws.pem). The wizard automatically detects the key you used to launch the instance.
    Your key must not be publicly viewable for SSH to work. Use this command if needed:

    chmod 400 xxxxxxxxxxx.pem

    Connect to your instance using its Public DNS:

    ec2-xxxxxxxx.xxxxxxxx.compute.amazonaws.com

Example:

ssh -i "xxxxxxxxxx.pem" ubuntu@ec2-xxxxxxxxxx.xxxxxxxxx.compute.amazonaws.com

Please note that in most cases the username above will be correct, however please ensure that you read your AMI usage instructions to ensure that the AMI owner has not changed the default AMI username. 


copy bold text under Example:
ssh -i "xxxxxxxx.pem" ubuntu@ec2-xxx-xxx-xxx.xxxxxx.compute.amazonaws.com

Go to folder where xxxxxx.pem file saved and open terminal from linux 

type chmod 400 xxxxxxxxxxx.pem

paste ssh -i "xxxxxxxx.pem" ubuntu@ec2-xxx-xxx-xxx.xxxxxx.compute.amazonaws.com

now follow steps from [HNP](https://github.com/ehackify/hnp)