# Packer multi platform VM image building  project


## Getting started
Please refer to the [documentation](packer project releated) for detailed instructions on how to get started with SloopStash Docker kit.
# Packer multi-platform VM image building project


## Getting started
```bash
# Switch to Packer project directory.
$ cd <PROJECT_DIR>

# Initialize Packer template.
$ packer init module/ubuntu-linux-24-04/virtualbox/amd64/server/main.pkr.hcl

# Validate Packer template.
$ packer validate module/ubuntu-linux-24-04/virtualbox/amd64/server/main.pkr.hcl

# Build VM image using Packer template.
$ packer build --force module/ubuntu-linux-24-04/virtualbox/amd64/server/main.pkr.hcl
```


## Get support
- [Issues](https://github.com/IAVJ/docker/issues)
- [Contact us](infovalan@gmail.com)
###