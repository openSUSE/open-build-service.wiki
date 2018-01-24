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

# Open Questions:
1. We need an AWS account. Can we create an OBS-Uploader user inside the AWS R&D account?
  - No we need a dedicated account with limited access.
2. SUSE offers two different kind of images in EC2: "on-demand-image" and "bring your own subscription".
  - To create the "on-demand-image" the root-volume swap trick is necessary to add the billing code to the image (this is what Studio did)
  - For "bring-your-own-subscription" normal upload is fine
  - openSUSE images do not have a billing code, normal upload should be fine
  - Question: Which upload method should OBS use (root-volume swap vs. normal upload)? Should the user be able to choose?
  - For now, the "bring-your-own-subscription" strategy is fine.
3. Maintaining of AMI to start helper instances
  - To start a helper instance, we need to maintain a list of AMI's
  - Depending on if we use "on-demand" images or "bring-your-own-subsriction" we need to maintain a different list (SUSE AMI's vs. Amazon AMI's)
  - The Amazon AMI's are quite stable, this shouldn't be a problem for now!
4. Should user be able to name the key pair different in Amazon or do we provide default name (e.g. obs). This is dependent on the region (1:n)
  - We plan to implement to generate a new key pair for each upload!
5. Should user be able to create a custom security group? We need SSH access on the helper instance which means he either needs to allow SSH on the default security group or create a custom and provide us the id.
This is dependent on the region (1:n).
  - We plan to implement to generate a dedicated security group for an upload!