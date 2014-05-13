People in the lab are sometimes given Amazon Web Services account credentials (and EC2 credentials, and other related credentials) so that they can use AWS resources for research activities.

### Setup

To set up such an account, see Ben.  Toegether, we'll:

1. Make a user in the langmead lab group.
2. Transfer your AWS Access Key ID and AWS Secret Key to you.  Be careful with the AWS Secret Key; that is for your eyes only.
3. Make a password, which you will use to log into the various AWS web interfaces, including the AWS Console.
3. Transfer any relevant EC2 keypairs to you.

Usually, all transfers of sensitive information will be via the HHPC cluster.  I.e. Ben will make a credential, transfer it to HHPC temporarily, then you will log into HHPC and copy it to your computer.  Ben will then delete all copies.