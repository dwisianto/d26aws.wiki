
- VSCode
  - SSH
  ```
  ~/.ssh/config
  ```
  - Workspaces: /kode/k25/
  ```
  /kode/k25/
  ```
  - VSNote
- OperatingSystem
  -  sudo dnf update -y
  -  sudo dnf -y install dnf-plugins-core # This package provides utilities for managing DNF repositories.

# Mount Drives

  - Ext4 Format
  ```
    lsblk
    sudo mkfs -t ext4 /dev/sdc  
    sudo mkdir /kode # use either 'work' or 'kode'
    sudo blkid /dev/sdc # get the UUID
    # etc/fstab
    UUID=<your_volume_UUID> /kode xfs defaults,nofail 0 0
    sudo mount -a
  ```
  - Change permissions 
  ```
  chown -R ec2-user:ec2-user /kode
  ```

## Home Directories

Home Directories are listed below
    - ~/.ssh
    - ~/.aws/
    - ~/.bashrc
    - ~/.bashrc.d/
    - ~/.bash25
    - ~/.bash26
- VSCode
  - VSNotes
    -   "vsnotes.defaultNotePath": "~/.bash25/note25vsn",
- Shortcuts
    - ~/d
    - ~/db


# Github

  - sudo dnf install git
  - ssh-keygen -t ed25519
  - git config --global user.name "Your Name"
  - git config --global user.email "your.email@example.com"
  - ~/.ssh/
  - ~/.ssh/config
  ```
  Host github.com
     User git     
     IdentityFile ~/.ssh/id_ed25519_mine
  ```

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

# Pi

- Conda
  -  Install in the /kode directory Miniconda3-latest-Linux-x86_64.sh
  ```
  wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
  ```
  - /kode/k25/acd25
    - ~/.condarc
    ```
    ~/.condarc
    conda config --set auto_update_conda False
    conda config --set auto_activate_base false
    ```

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


# Docker

  - sudo dnf install -y docker
  - sudo systemctl enable docker
  - sudo systemctl start docker

# Apps

## Django
  - https://djangopackages.org/grids/g/file-managers/

## FastAPI
  - https://github.com/marciovrl/fastapi
 

