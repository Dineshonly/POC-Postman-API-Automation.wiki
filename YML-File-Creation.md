To change the branch folder before triggering the build in an Azure Pipeline, you can create a script that checks out the specific branch and runs the build commands. This script can be integrated into your Azure Pipelines YAML file.

### Azure Pipeline YAML Configuration with Branch Checkout

1. **Set Up Your Azure DevOps Repository**:
   - Ensure your Postman collections and environment files are committed to your repository under `POC-Postman-API-Automation/main`.

2. **Create an Azure Pipeline YAML File**:
   - Create a file named `azure-pipelines.yml` in the root of your repository.

3. **Configure the Pipeline YAML**:
   - Use the following example to set up your pipeline. This script will:
     - Install Node.js.
     - Install Newman.
     - Clone your repository.
     - Checkout the desired branch.
     - Run the Postman collections with the specified environments.
     - Generate an HTML report.

### Example `azure-pipelines.yml`

-------------------------------------------------------------------------------
```
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

variables:
  BRANCH_NAME: 'feature-branch' # Change this to the branch you want to check out

steps:
- task: NodeTool@0
  inputs:
    versionSpec: '14.x'
  displayName: 'Install Node.js'

- script: |
    npm install -g newman newman-reporter-htmlextra
  displayName: 'Install Newman and htmlextra reporter'

- checkout: self
  displayName: 'Checkout Repository'

- script: |
    git fetch origin
    git checkout $(BRANCH_NAME)
    git pull origin $(BRANCH_NAME)
  displayName: 'Checkout Specific Branch'

- script: |
    newman run "POC-Postman-API-Automation/Sample API/Sample API Details.postman_collection.json" \
    -e "POC-Postman-API-Automation/Sample API/Sample API Utils.postman_environment.json" \
    -r htmlextra --reporter-htmlextra-export "POC-Postman-API-Automation/Sample API/Enhanced-report.html"
  displayName: 'Run Newman Collection'

- task: PublishPipelineArtifact@1
  inputs:
    targetPath: 'POC-Postman-API-Automation/Sample API/Enhanced-report.html'
    artifact: 'postman-report'
  displayName: 'Publish HTML Report'
```
-------------------------------------------------------------------------------

### Explanation

1. **Variables**:
   - `BRANCH_NAME`: Specifies the branch you want to check out. Change this to the desired branch name.

2. **Steps**:
   - **NodeTool@0**: Installs Node.js (version 14.x).
   - **Install Newman and htmlextra reporter**: Installs Newman and the `htmlextra` reporter globally.
   - **Checkout Repository**: Checks out your repository code to the agent.
   - **Checkout Specific Branch**: Fetches the latest branches, checks out the specified branch, and pulls the latest changes from the remote repository.
   - **Run Newman Collection**: Runs the Newman command using the collection and environment files from your repository and generates the HTML report.
   - **Publish HTML Report**: Publishes the HTML report as a pipeline artifact.

### Running the Pipeline

1. **Push your YAML file** to your repository.
2. **Navigate to Azure DevOps** and set up the pipeline if not already done:
   - Go to Pipelines > New Pipeline.
   - Select your repository and follow the steps to configure it.
3. **Run the pipeline**:
   - Once the pipeline is set up, it will run automatically on new commits to the `main` branch.
   - You can also manually trigger the pipeline from the Azure DevOps interface.

### Accessing the Report

- The HTML report (`Enhanced-report.html`) will be generated in the same directory as the collection and environment files.
- The report will be available in the pipeline run summary under the "Artifacts" section.

This configuration allows you to change the branch folder before triggering the build, ensuring that the pipeline uses the latest code from the specified branch.