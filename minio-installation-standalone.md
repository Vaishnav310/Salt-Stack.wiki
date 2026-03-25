Server Installation

System Preparation
Update host packages and install the Go programming language runtime.

Update System:


 sudo apt update && sudo apt upgrade -y




Install Go:

 sudo apt install -y golang-go





Binary Installation
Install the MinIO server binary directly from the source repository.

go install github.com/minio/minio@latest



Directory & Permissions
Create a dedicated storage path and assign restricted ownership to the service account.

Create storage directory:


sudo mkdir -p /s3data/minio



Assign ownership:


sudo chown -R ecsadmin:ecsadmin /s3data/minio



Set permissions:


sudo chmod 750 /s3data/minio



Initial Service Launch
Configure administrative credentials and start the service with a dedicated console port.

export MINIO_ROOT_USER=minioadmin



export MINIO_ROOT_PASSWORD='@dm!nP@$$$$$$0rd'



Start Command:


env | grep MINIO_ROOT
minio server /s3data/minio --console-address ":9001"