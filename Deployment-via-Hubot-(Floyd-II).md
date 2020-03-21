Information

To automate our deployments to all environments, we are using the node-ecs-deployer package. This package performs the following steps:

    Checks all dependencies exist (docker image, AWS cluster, and AWS ECS Service).
    Registers a new task definition, based on the most recent one, for the new image version.
    Updates the ECS service to use the new task definition.
    Scales the AWS cluster up by 2x so that we can support both versions concurrently.
    Waits for the deployment to complete.
    Scales the cluster back down to what it was before.

We have developed a deploy.js script to automatically invoke the node-ecs-deployer package during continuous integration.

To make production and one-off deployments easier, we have developed a custom script for use with hubot, and hipchat. Our hubot robot goes by the alias Floyd.
Authentication

Floyd will only allow deployment requests to come from users that have the 'deployer' role. These roles are hubot specific and implemented with this plugin: https://github.com/hubot-scripts/hubot-auth
The deployer role can be granted by any admin using the following command: 

@Floyd Users_full_name has role deployer

For example: @Floyd Tim Allen has role deployer. Floyd will respond with a confirmation message that the user has been given the role. 
Checkout the library github page for more commands regarding role/user management.

Note: Brad Seefeld and Richa Rajwar are admins and can grant admin privileges to other users.
You can also become admin by adding your HipChat user id to the HUBOT_AUTH_ADMIN environment variable in the hubot task definition on AWS (no spaces between id's), but this should not be a part of normal procedure. This is just being documented here as a last-resort method.
Floyd's Home

Floyd is currently living in the Hubot-ECSCluster. He is maintained with the "hubot" task definition using our hubot docker image, which is running on a manually created container instance (following instructions here: http://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_container_instance.html). He is configured to use the dev redis instance to keep track of a little bit of state he needs (user roles, command history, etc). There is an AWS IAM group called 'deployers' which Floyd has a user account in. This gives him access to AWS resources needed to perform a deploy.
Deployment Steps
0. The order for the deploy is Bedrock (when necessary), then API, then Webapp 

Repeat the following steps for each application.
1. Did you do step 1?

See the Deploy to Production section in our Branching Workflow document
(We will want to tag both the Webapp and the API in Github during this deploy process) 
2. Setting up Docker Image on ECR

This is the image that Floyd will be deploying to AWS in the next step.

CircleCi automatically builds and pushes a new image to ECR for each push to the master branch (which will be auto-deployed to the Staging Stack). These images are tagged using the keyword "master".
To tag the image for a push to production: 

    You will need to have IAM permissions for ECR, as well as the AWS CLI installed.

                "Action": [
                    "ecr:BatchCheckLayerAvailability",
                    "ecr:BatchGetImage",
                    "ecr:CompleteLayerUpload",
                    "ecr:DescribeImages",
                    "ecr:GetAuthorizationToken",
                    "ecr:GetDownloadUrlForLayer",
                    "ecr:InitiateLayerUpload",
                    "ecr:ListImages",
                    "ecr:PutImage",
                    "ecr:UploadLayerPart"
                ]


    Log in to ECR by running the output of the following command

    aws ecr get-login --no-include-email --region us-east-1


    Determine the "master-*" image that needs to be deployed, then pull it from ECR

    docker pull 398281700123.dkr.ecr.us-east-1.amazonaws.com/{repo_name}:master-{build_number}


    Tag the image with the production tag for deploy
    Webapp Releases shows our list of releases. We will generally release using the next minor version.

    docker tag 398281700123.dkr.ecr.us-east-1.amazonaws.com/{repo_name}:master-{build_number} 398281700123.dkr.ecr.us-east-1.amazonaws.com/{repo_name}:{release_version_tag}


    Push the new tag up to ECR

    docker push 398281700123.dkr.ecr.us-east-1.amazonaws.com/{repo_name}:{release_version_tag}


    ALTERNATIVELY:
        can use the AWS CLI to re-tag an image without needing to pull it locally: http://docs.aws.amazon.com/AmazonECR/latest/userguide/retag-aws-cli.html

3. Check that Floyd is running

    Floyd runs off of an ECS Task on AWS. This task isn't managed by ASG or ELB, so it's possible that Floyd could be offline when he is needed.
    If Floyd doesn't respond to commands from Slack, do the following steps to get him online. 
    Go to the AWS ECS page and click Hubot-EcsCluster
    Click the tasks tab
    Click "stop all tasks"
    Wait a minute or so for the service to start up a new task
    Once the new task is running, Floyd should respond to commands.

4. Deploying with Floyd

    Floyd is always listening on the HipChat channels he has been invited to.
    We will want to run the deploy from the DevOps room. You can request him to perform a deploy using the following template:

@Floyd deploy <webapp|api> version <tag> to <environment>

    You will need to indicate whether you're deploying the "webapp" or the "api". The tag should match a docker image tag on quay.io. The environment should match one of dev, test, staging or production. You can manage environment configuration here. None of the details here are sensitive, so it is safe to check these in to SCM.
    After sending Floyd a deploy command, he will respond @<you> with status updates on the progress of the deploy. You will see the status updates generally follow the outline of the deploy process above. If there are any errors, he will print the error message in HipChat as well.

4.1 Deploy Bedrock

    Bedrock is used by API and Webapp, so if there are changes, deploy this first.
    The following is an example command to deploy Bedrock. Replace the tag with the correct version to deploy. 

@Floyd deploy identity version 1.8.0 to production

4.2 Deploy the API

    The API will usually need to be deployed before the webapp to ensure compatibility.
    The following is an example command to deploy the API. Replace the tag with the correct version to deploy. 

@Floyd deploy api version 2.13.0 to production

4.3 Deploy the Webapp

    We will then deploy the webapp after the new API version is out.
    The following is an example command to deploy the Webapp. Replace the tag with the correct version to deploy.

@Floyd deploy webapp version 2.18.0 to production

4.4 Deploy to Beta (While applicable)

    We will finish the deploy by pushing updates to the Beta stack (while it exists). 
    Setup steps to build the image: 

git checkout project-collaboration
git fetch origin
git merge origin/project-collaboration
// there shouldn't be conflicts, but fix if there are
docker build -t quay.io/flukenetworks/lopez-web:3.0.0-rc{build-number} .
docker push quay.io/flukenetworks/lopez-web:3.0.0-rc{build-number}

    Then we can deploy the newly built image.
    The following is an example command to deploy the Webapp. Replace the tag with the correct version to deploy.

@Floyd deploy webapp version 3.0.0-rc59 to beta

4.4.1 Deploy to Beta Staging Stack (While applicable)

    We will use a Beta Staging stack in order to do regression testing before releasing to Beta.
    The image should already be automatically built with each merge
    The following is an example command to deploy to Beta Staging. Replace the tag with the correct version to deploy.

@Floyd deploy webapp version 3.0.0-rc79 to betaStaging

Post Deployment

    Check to make sure post deployment steps are completed: Post-Deploy steps