1.  First create a new VPC if one isn’t already created
	- Set name
	- CIDR block can be set to 10.0.0.0/24
	- No ipv6

2. Create a new subnet if one isn’t already there
	- Set name
	- VPC should be one create above
	- Unless needed set no preference for availability zone
	- IPv4 block can be 10.0.0.0/24

3. Create a new internet gateway if one doesn’t already exist
	- Attach the gateway to the new VPC you made above

4. Create a new route table if one doesn’t already exist
	- There should be a route (not route table) already preset from 10.0.0.0/24 to local, make sure you add a new one from 0.0.0.0/0 to the internet gateway made above

5. Check to make sure the route table is assigned to the subnet created above.
	- It should say the route table is explicitly assigned to “1 Subnet”

**Script should start here assuming the above is already set up**

6. Launch a new EC2 instance with the following configuration
	- Amazon Linux AMI
	- t2.micro
	- VPC create above (should only be one)
	- Subnet create above (should only be one)
	- auto-assign public ip set to enable
	- IAM role set to “Thunder-Lightning” (or whatever we have during release)
	- shutdown behavior set to Stop
	- 8GB storage General purpose SSD (GP2)
	- Use thunder security group (or whatever we have during release)

7. Transfer the jar to ~/thunder/ and the config.yaml file to the same place then run the jar with the following command: java -jar application-*.jar server config.yaml (Note: Java 1.8 required)
	- If java 1.8 is not installed do the following:
		- sudo yum install java-1.8.0
		- sudo yum remove java-1.7.9-openjdk