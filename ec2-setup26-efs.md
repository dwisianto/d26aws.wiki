
1. efs-docs
  1. [mount-different-region](https://docs.aws.amazon.com/efs/latest/ug/mount-different-region.html)
1. Tutorial
  1. [e5](https://www.youtube.com/watch?v=FBHhdkEQuTE)
  1. [efs4](https://www.youtube.com/watch?v=GG8PAAOUGBg)
  1. [efs3](https://www.youtube.com/watch?v=BILHiDG72CA)
1. Installation
```
sudo yum -y install amazon-efs-util
sudo dnf install amazon-efs-utils 
```
1. Create EFS
   1. create EFS SecurityGroup 

## Basic Setup

```
# ec2-sec-group-east2b-zeros251102o
# ssh and network drive and web app
# us-east-2b
# us-east-1e
# sudo mount -t efs -o tls fs-04.efs.us-east-2.amazonaws.com:/ /efs
# EFS-IP address EFS.IP.27.112
echo "EFS.IP.27.112 fs-04.efs.us-east-2.amazonaws.com:" | sudo tee -a /etc/hosts

# Edit the **etc/fstab**
# fs-12345678.efs.<region>.amazonaws.com:/ /efs nfs4 defaults,_netdev 0 0
```

## Cross Region

[mount-different-region](https://docs.aws.amazon.com/efs/latest/ug/mount-different-region.html)

```
Access the terminal for your EC2 instance through Secure Shell (SSH), and log in with the appropriate user name. For more information, see Connect to your EC2 instance in the Amazon EC2 User Guide.
Locate the /etc/amazon/efs/efs-utils.conf file, and open it using your preferred editor.

Locate the following line:
#region = us-east-1
Uncomment the line.

If the file system is not located in the us-east-1 Region, replace us-east-1 with the ID of the Region in which the file system is located.

Save the changes.
echo "172.31.27.112 fs-0446569166155e5a6.efs.us-east-2.amazonaws.com:" | sudo tee -a /etc/hosts
```


```
work26> sudo emacs -nw /etc/amazon/efs/efs-utils.conf
 work26> echo "EFS.IP.27.112 fs-1234.efs.us-east-2.amazonaws.com:" | sudo tee -a /etc/hosts
EFS.IP.27.112 fs-1234.efs.us-east-2.amazonaws.com:
```
Manual Mounting
```
sudo mount -t efs -o tls fs-0446569166155e5a6.efs.us-east-2.amazonaws.com:/ /efs
```
Edit the ***/etc/fstab**
## Youtube2





## Youtube3

### EC2 Security Group

- myWebServerSecurityGroup
- InBoundRule

- Customize
- Disable AutomaticBackup
- Transition to IA

- MountTarget
- US-EAST1a
- US-EAST2a



