# Create new Ubuntu Instance

https://aws.amazon.com/console/

https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#Home:

## Create new server instance

**Step 1**

Ubuntu Server 18.04 LTS (HVM), SSD Volume Type - ami-024a64a6685d05041 (64-bit x86)

**Step 2**

(Select t2.micro free tier)
t2.micro (Variable ECUs, 1 vCPUs, 2.5 GHz, Intel Xeon Family, 1 GiB memory, EBS only)

**Step 3**

Default

**Step 4**

Default

**Step 5**

Default

**Step 6 (Security Groups)**

[[https://github.com/SmartJSONEditor/ServerSideSwift_VaporConfigurations/blob/master/images/Image%202019-06-28%20at%207.14.09%20PM.png]]

Review and launch instance, create and save security key to be able to ssh into server.
Store the SSH key somewhere as you will need to connect to EC2 instance. 

Launch instance and check its status

