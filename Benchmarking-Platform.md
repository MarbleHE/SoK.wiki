# System Overview

## Folder Structure

// TODO: Document me!

## Workflow: Base Images

// TODO: Document me!

## Workflow: Run Evaluation

// TODO: Document me!

# Run Benchmarks

The benchmarks can be executed by triggering the `repository_dispatch` event.
This event cannot be executed via the GitHub website. 
A `POST` request must be invoked, for example, via cURL.
For that, it is require to authenticate to the GitHub API using a personal access token, which can be created in the [Developer Settings](https://github.com/settings/tokens) of your profile.

## via cURL

Replace `your-username` with your GitHub username and `your-personal-access-token` with your previously generated access token.

```
curl -X POST https://api.github.com/repos/MarbleHE/SoK/dispatches -H 'Accept: application/vnd.github.everest-preview+json' -u your-username:your-personal-access-token --data '{"event_type": "run_benchmarks"}' 
```

## via VSCode

1. Install the [GitHub Actions](https://marketplace.visualstudio.com/items?itemName=cschleiden.vscode-github-actions) extension
2. When prompted for a PAT, enter your personal access token.
3. Right-click on the workflow and choose _trigger workflow_ (see the workflow's description page for details).

# Status Monitoring

The progress of the workflow execution can be observed on the workflow's [status page](https://github.com/MarbleHE/SoK/actions?query=workflow%3Arun_benchmarks).
Note that the workflow continues after sending the respective commands to the created EC2 instances, i.e., it does not wait until the command execution finished.

At the end of the workflow execution, a command ID and a AWS CLI command is printed.
This can be used to check the SSM task progress and its output is given as an example in the following: 
```
> aws ssm list-command-invocations --command-id ad7a56c1-20f1-4413-b4eb-407171711a04 --details
{
    "CommandInvocations": [
        {
            "CommandId": "ad7a56c1-20f1-4413-b4eb-407171711a04",
            "InstanceId": "i-02c20258e4880cfe6",
            "InstanceName": "",
            "Comment": "Executed by Github Actions",
            "DocumentName": "AWS-RunShellScript",
            "DocumentVersion": "",
            "RequestedDateTime": "2020-07-20T15:55:04.416000+02:00",
            "Status": "InProgress",
            "StatusDetails": "InProgress",
            "StandardOutputUrl": "",
            "StandardErrorUrl": "",
            "CommandPlugins": [
                {
                    "Name": "aws:runShellScript",
                    "Status": "InProgress",
                    "StatusDetails": "InProgress",
                    "ResponseCode": -1,
                    "Output": "",
                    "StandardOutputUrl": "",
                    "StandardErrorUrl": "",
                    "OutputS3Region": "",
                    "OutputS3BucketName": "",
                    "OutputS3KeyPrefix": ""
                }
            ],
            "ServiceRole": "",
            "NotificationConfig": {
                "NotificationArn": "",
                "NotificationEvents": [],
                "NotificationType": ""
            },
            "CloudWatchOutputConfig": {
                "CloudWatchLogGroupName": "",
                "CloudWatchOutputEnabled": false
            }
        }
    ]
}
```

# Retrieving Results

The results must manually be retrieved from the S3 bucket [sok-repository-eval-benchmarks](https://s3.console.aws.amazon.com/s3/buckets/sok-repository-eval-benchmarks/?region=us-east-2&tab=overview).
