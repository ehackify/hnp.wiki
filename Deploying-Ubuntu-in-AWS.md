## Installation of Ubuntu
_________________________

+  Login to AWS Console

+ _Click_ Services

+ _Click_ EC2

+ _Click_ Instances

+ _Click_ Launch Instance

+ _Click_ Select > Ubuntu Server 18.04 LTS (HVM), SSD Volume Type - ami-0b44050b2d893d5f7 (64-bit x86) / ami-0dc231c09aef801ea (64-bit Arm)

+ _Click_ Next: Configure Instance Details > Add Storage > Next: Add Tags > Next: Configure Security Group > 

	_Click_ Add Rule 
	_Fill_ Port Range > 80
	_Change_ Source > Custom to Anywhere
	
	_Click_ Add Rule
  	_Fill_ Port Range > 443
  	_Change_ Source > Custom to Anywhere

 	_Click_ Add Rule
	_Fill_ Port Range > 3000
  	_Change_ Source > Custom to Anywhere  
	
+ _Click_ Review and Launch

+ _Click and select_ Create a new key pair 
	> type a Key pair name eg: ehackify
		> click Download Key Pair 

### Save this file in your mail as backup, if lost instance will not be able to access using ssh !!!

Your Ubuntu instance is ready to install HNP server


## Accessing SSH
_____________

+ Login to AWS Console

+ _Click_ Services

+ _Click_ EC2

+ _Click_ Instances

+ _Click_ Connect


_To access your instance:_
    _Open an SSH client. (find out how to connect using PuTTY)_
    _Locate your private key file (xxxxxxxxx.pem). The wizard automatically detects the key you used to launch the instance._

 _Your key must not be publicly viewable for SSH to work. Use this command if needed:_

    _chmod 400 xxxxxxxxxxx.pem_

_Connect to your instance using its Public DNS:_

    _ec2-xxxxxxxx.xxxxxxxx.compute.amazonaws.com_

_Example:_

    _ssh -i "xxxxxxxxxx.pem" ubuntu@ec2-xxxxxxxxxx.xxxxxxxxx.compute.amazonaws.com_

_Please note that in most cases the username above will be correct, however please ensure that you read your AMI usage instructions to ensure that the AMI owner has not changed the default AMI username. _


_Copy bold text under_ Example:
    
    ssh -i "xxxxxxxx.pem" ubuntu@ec2-xxx-xxx-xxx.xxxxxx.compute.amazonaws.com

Go to folder where xxxxxx.pem file saved and open terminal from linux 

Type:

    chmod 400 xxxxxxxxxxx.pem

Paste: 

    ssh -i "xxxxxxxx.pem" ubuntu@ec2-xxx-xxx-xxx.xxxxxx.compute.amazonaws.com

Now follow steps from [HNP](https://github.com/ehackify/hnp) to install HNP