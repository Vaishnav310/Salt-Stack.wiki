MinIO Client (mc) Setup
The mc tool provides a command-line interface to manage your storage clusters.

Installation Steps


Download:

wget https://dl.min.io/client/mc/release/linux-amd64/mc




Make Executable:

chmod +x mc




Move to Path:

sudo mv mc /usr/local/bin/mc





Server Alias Configuration
Connect the client to the server instance:

mc alias set truenas-minio http://192.168.158.34:9000 minioadmin '@dm!nP@$$$$$w0rd'




3. User Creation

Add Secondary User

mc admin user add truenas-minio minioadmin2 'abc123!@#'




4. WORM & Immutability Configuration
WORM policies ensure that data cannot be deleted or overwritten, satisfying legal and regulatory requirements.

Step 1: Initialize Immutable Bucket
Note: Object Locking must be enabled at the time of bucket creation.

Add User:


mc admin user add truenas-minio minion 'StrongPassword!123'



Create Bucket:


mc mb --with-lock truenas-minio/imu



Enable Versioning:


mc version enable truenas-minio/imu



Step 2: Set Retention Policy
Configure COMPLIANCE mode retention. In this mode, even the root user cannot delete objects until the retention period has passed.

mc retention set --default COMPLIANCE 1825d truenas-minio/imu


Verify:

mc retention info truenas-minio/imu



5. Create a least-privilege immutable policy
Create a file named imu-immutable-policy.json:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject"
      ],
      "Resource": [
        "arn:aws:s3:::imu/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetBucketLocation"
      ],
      "Resource": [
        "arn:aws:s3:::imu"
      ]
    }
  ]
}



Note
This policy explicitly excludes:

DeleteObject
PutObjectRetention
PutObjectLegalHold
DeleteObjectVersion

This prevents any modification.


6. Add and attach the policy

mc admin policy create truenas-minio imu-immutable imu-immutable-policy.json
mc admin policy attach truenas-minio imu-immutable --user minion