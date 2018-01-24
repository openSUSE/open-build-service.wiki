We will implemented role based access for uploading images from OBS to a user's AWS account.
Therefore we will setup an external ID to grant access to a third party (OBS).
For more information see:
- http://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-user_externalid.html
# Benefits
- We do not need to store any credentials or secrets, we will store an Amazon Resourcename (ARN) instead
- User can easily revoke access for OBS
- More granular access rights

# OBS Admin
1. Create user in AWS with the policy sts:AssumeRole
- This user will only be used to create temporary credentials, to upload and create the image we will use the temporary credentials. Therefore there will be no costs on this account.
2. Create key pair
- Public key pair gets provided to the user which he needs to add to his Amazon account
- Private key will be used to SSH into the helper instance and scp the image into it

# OBS User
To grant a third party (OBS) access, the user has to create a role and add the public key of OBS:
1. Go to "IAM" -> "Roles" and click "Create role"
2. Select "Another AWS Account"
3. Enter "Account ID" (OBS account, http://docs.aws.amazon.com/general/latest/gr/acct-identifiers.html)
4. Select option "Require external ID" and enter the External ID provided by OBS (Unique customer id)
5. Select permission "EC2"
6. Add obtained ARN to OBS (this is the only information what we store from the user)
7. Go to the Region you want to upload the image
8. Go to "Network & Security" -> "Key Pairs" -> "Import Key Pair" and upload/paste OBS key pair
9. Make sure that default security group has the permission to SSH into the machine (maybe we need also a special security group for this)

# OBS implementation
1. OBS frontend will provide a step by step guide to help user setting up role and importing the SSH public key (see previous steps)
2. OBS will only store the ARN (AWS role) and create a unique user id, both are no secrets and therefore no encryption will be necessary
3. OBS will call an upload job on the backend, which will do:
- Obtain temporary credentials with the ARN and unique user id (external id), they're only valid for 1 hour and get destroyed after the upload job finished (http://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html)
- Upload the image using the temporary credentials with ec2uploadimg