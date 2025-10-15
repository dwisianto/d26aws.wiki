


# EC2

- mount /kode
```
    lsblk
    sudo mkfs -t ext4 /dev/sdc  # Or ext4, depending on your preference
    sudo mkdir /kode
    sudo blkid /dev/sdc
    # etc/fstab
    UUID=<your_volume_UUID> /kode xfs defaults,nofail 0 0
    sudo mount -a
```
- miniconda
- 


# Bedrock

- 10/14 [Embedding](https://www.youtube.com/watch?v=HaUe2AN210g) - [Embedding-gh](https://github.com/debnsuma/fcc-ai-engineering-aws)
- 10/15 KnowledgeBase 
- Knowledge-Base
- Embedding
- Flow

# Agent
  - Strands
    - [Blogs](https://aws.amazon.com/blogs/opensource/introducing-strands-agents-an-open-source-ai-agents-sdk/)