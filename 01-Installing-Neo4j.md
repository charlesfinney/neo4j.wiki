# Installing Neo4j on Ubuntu - Step by Step guide
#### A. Before we install neo4j you should check java is installed in your system using;  
`java -showversion`  
#### B. If you have java skip to [Step 1](#step-1) is not installed on your system then install java using;  
`sudo add-apt-repository ppa:webupd8team /java // we need to run this command for install java`  
#### C. Make sure to update all dependency using;  
`sudo apt-get update`  
#### D. Install java now using;    
`sudo apt-get install oracle-java8-installer`  
#### E. After installing java please update all packages using;
`sudo apt-get update`  
***
#### Step 1 
with Java installed we will start the installation process for neo4j using;  
  
`wget -O - https://debian.neo4j.org/neotechnology.gpg.key | sudo apt-key add -`  
  
#### Step 2
then continue with;  
  
`echo 'deb http://debian.neo4j.org/repo stable/' >/tmp/neo4j.list`  
  
#### Step 3
  
