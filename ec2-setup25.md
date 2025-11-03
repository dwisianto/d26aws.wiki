
# Setup

## Dot Aws
  - ~/.aws25/ec25/east2/zerosYYMMDD
  - ~/.aws25/ec2/east1/
  - ~/.aws25/ec25/east1/zerosYYMMDD
  ```
ec_ip=ABC 
ec_ip=XYZ
ec_pem_loc=`pwd`
ec_pem=ones251015.pem
chmod 400 ${ec_pem_loc}/${ec_pem}
ec_x="ssh -i ${ec_pem_loc}/${ec_pem} ec2-user@${ec_ip}"
ec__(){ x=ec_x && eval ${!x} ; }
ec_(){ x=ec_x && echo ${!x} ; } 
ec(){
    x=ec_x && echo ${!x}
}
  ```
  - OperatingSystem
    - sudo dnf install emacs
    - sudo dnf update -y
    - sudo dnf -y install dnf-plugins-core # This package provides utilities for managing DNF repositories.
## VSCode
  - SSH from a client home directory **~/.ssh/config**
  ```
  Host onesYYMMDD
  User ec2-user
  HostName xx.xx.xx.xxx
  IdentityFile ~/.aws25/onesYYMMDD.pem
  ```
  - ToDo: Moving ~/.aws25 to ~/.ssh/ec25/eastXX

### Extensions
  
- python 
- vsnotes  
- bookmarks - alefragnani.Bookmarks


# Mount Drives


## From Exisiting volume

- Device Name is /dev/sdf
  ```
  $ sudo blkid /dev/sdf 
  $ sudo lsblk
  ```
- work262
  ```
  mkdir /work262
  
  ```  
- Edit the **/etc/fstab**
  ```
    # etc/fstab
    UUID=<your_volume_UUID> /work262 ext4 defaults,nofail 0 0
    ```
- Mounting the drives  
  ```
  sudo chown -R ec2-user:ec2-user /work262
  sudo mount -a
  ```

## From scratch

### Formatting

  - Ext4 Format
  ```
    sudo lsblk
    sudo mkdir /work26
    sudo mkfs -t ext4 /dev/sdf  
    sudo blkid /dev/sdf # get the UUID
    # etc/fstab
    UUID=<your_volume_UUID> /work26 ext4 defaults,nofail 0 0
    sudo mount -a
  ```


### Attaching

  ```
    sudo lsblk
    sudo mkdir /work26
    # etc/fstab
    UUID=<your_volume_UUID> /work26 ext4 defaults,nofail 0 0
    sudo mount -a
  ```


### Permission
  - Change permissions 
  ```
  chown -R ec2-user:ec2-user /work26
  ```





# Swapfile

- [ec2-memory-swap-file](https://repost.aws/knowledge-center/ec2-memory-swap-file)
- [ec2swap.pdf](https://github.com/user-attachments/files/23237452/ec2swap.pdf)
- [swap2](https://stackoverflow.com/questions/39791117/creating-a-swap-partition-in-aws-ec2)


### SwapFileAwsEc2

- [ec2-memory-swap-file](https://repost.aws/knowledge-center/ec2-memory-swap-file)
- Run the dd command to create a swap file on the root file system. Note: In the command, bs is the block size and count is the number of blocks. The size of the swap file is the block size option multiplied by the count option in the dd command. Adjust these values to determine the swap file size. The block size that you specify must be less than the available memory on the instance, or you receive the memory exhausted error. In the following example dd command, the swap file is 4 GB (128 MB x 32):
```
$ sudo dd if=/dev/zero of=/swapfile bs=128M count=32 # For 4 GB
$ sudo dd if=/dev/zero of=/swapfile bs=128M count=16 # For 2 GB(128 MB x 16)
```
- To update the read and write permissions for the swap file, run the following command:
```
$ sudo chmod 600 /swapfile
```
- To set up a Linux swap space, run the following command:
```
$ sudo mkswap /swapfile
```
- To add the swap file to swap space and make the swap file available for immediate use, run the following command:
```
$ sudo swapon /swapfile
```
- To verify that the procedure was successful, run the following command:
```
$ sudo swapon -s
```
- To start the swap file at boot time, edit the /etc/fstab file. Open the file in the editor, and then run the following command:
```
$ sudo vi /etc/fstab
```
- Add the following new line at the end of the file:
```
/swapfile swap swap defaults 0 0
```





# Github

  - sudo dnf install git
  ```
  sudo dnf install git
  ```
    - git config --global user.name "zeros"
    - git config --global user.email "zeros@mail.com"
    - git config --global --add --bool push.autoSetupRemote true
  - cd ~/.ssh
  - ssh-keygen -t ed25519
  - SSH Configuration File
  ```
  touch ~/.ssh/config
  chmod 400 ~/.ssh/config
  ```
  - Edit the **~/.ssh/config** as follows.
  ```
  Host github.com
     User git     
     IdentityFile ~/.ssh/id_ed25519_mine
  ```
  - Copy the public key to the github settings
  ```
  cat ~/.sh/id_ed25519.pub
  ```
  - The authorized_keys will be updated after cloning from the git 
  ```
  cat  ~/.ssh/authorized_keys  
  ```

## Home Directories

- ln -s /work26/dots/bash25rc ~/.bash25.d
Home Directories are listed below
```
    - ~/.ssh
    - ~/.aws/
    - ~/.bashrc
    - ~/.bashrc.d/
    - ~/.bash25
    - ~/.bash26
```
- VSCode
  - VSNotes
    -   "vsnotes.defaultNotePath": "~/.bash25/note25vsn",
  - Workspaces: /kode/k25/
  ```
  /kode/k25/
  ```
  - VSNote
- Shortcuts
    - ~/d
    - ~/db




# AWS

## aws cli
  - aws configure
  - ~/.aws/credentials
  - ~/.aws/config
  - ~/.aws/credentials_env
  ```
  export AWS_
  export AWS_
  export AWS_
  ```

## Pi

### Conda

  -  Install **Miniconda3-latest-Linux-x86_64.sh** in the **/workYY** directory
  ```
  wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
  ```
    - Accept The Term of Service 
    - conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
    - conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r  
- /work26/acd_
    - acd
    - acd_jpy
    - acd_
    - ~/.condarc
    ```
    conda config --set auto_update_conda False
    conda config --set auto_activate_base False
    ```

#### Locations

- ln -s /workYY/dots/bashYYrc ~/.bashYY.d

### Jupyter

### Jupyter Setup

- Jupyter
  - conda create --name
  - conda 
  - conda activate jupyter-env
  - jupyter lab --ip 0.0.0.0 --port 8888
  - jupyter server list
  -  
- Jupyter Password
  ```
  jupyter lab --generate-config
  jupyter lab password
  ```



 




# Etc

### Apps

  - https://djangopackages.org/grids/g/file-managers/
  - https://github.com/marciovrl/fastapi

### Elastic IP
### LoadBalancer
### Docker

  - sudo dnf install -y docker
  - sudo systemctl enable docker
  - sudo systemctl start docker
