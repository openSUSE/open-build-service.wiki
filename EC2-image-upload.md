We will implemented role based access for uploading images from OBS to a user's AWS account.
Therefore we will setup an external ID to grant access to a third party (OBS).
For more information see:
- http://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-user_externalid.html
# Benefits
- We do not need to store any credentials or secrets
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

## Uploader
```ruby
require 'json'
require 'ostruct'

DURATION = 60 * 60
PRIVATE_KEY = "/home/cbruckmayer/Downloads/obs.pem"
KEY_NAME = "obs"
REGION = "us-east-2"

if ARGV.length != 3
  raise "Wrong number of arguments, please provide: image path, ARN and external id"
end

image_path = ARGV[0]
arn = ARGV[1]
external_id = ARGV[2]

def get_credentials(arn, external_id)
  # use aws tool to get the temporary credentials
  # AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY need to be set as environment variables
  # or in .aws/credentials (see aws configure)
  cmd = "aws sts assume-role "\
  + "--role-arn #{arn} --external-id #{external_id} --role-session-name obs --duration-seconds #{DURATION}"
  output = `#{cmd}`
  json = JSON.parse(output)

  OpenStruct.new(
    access_key_id: json['Credentials']['AccessKeyId'],
    secret_access_key: json['Credentials']['SecretAccessKey'],
    session_token: json['Credentials']['SessionToken']
  )
end

def upload_image(image, credentials)
  name = File.basename(image, '.tar.gz')
  # Provide security group or add SSH access permission to default security group
  # --security-group-ids #{security_groups} ?
  cmd = "ec2uploadimg --description 'obs uploader' --machine x86_64 --name #{name} --region #{REGION} " \
    + "--secret-key #{credentials.secret_access_key} --access-id #{credentials.access_key_id} --ssh-key-pair #{KEY_NAME} " \
    + "--private-key-file #{PRIVATE_KEY} --session_token=#{credentials.session_token} --verbose #{image} > result.log"

  `#{cmd}`
end

credentials = get_credentials(arn, external_id)
upload_image(image_path, credentials)
```

# Open Questions:
1. We need an AWS account. Can we create an OBS-Uploader user inside the AWS R&D account?
2. SUSE offers two different kind of images in EC2: "on-demand-image" and "bring your own subscription".
  - To create the "on-demand-image" the root-volume swap trick is necessary to add the billing code to the image (this is what Studio did)
  - For "bring-your-own-subscription" normal upload is fine
  - openSUSE images do not have a billing code, normal upload should be fine
  - Question: Which upload method should OBS use (root-volume swap vs. normal upload)? Should the user be able to choose?
3. Maintaining of AMI to start helper instances
  - To start a helper instance, we need to maintain a list of AMI's
  - Depending on if we use "on-demand" images or "bring-your-own-subsriction" we need to maintain a different list (SUSE AMI's vs. Amazon AMI's)
4. Should user be able to name the key pair different in Amazon or do we provide default name (e.g. obs). This is dependent on the region (1:n)
5. Should user be able to create a custom security group? We need SSH access on the helper instance which means he either needs to allow SSH on the default security group or create a custom and provide us the id.
This is dependent on the region (1:n).