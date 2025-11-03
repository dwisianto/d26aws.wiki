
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


## Cross Region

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



