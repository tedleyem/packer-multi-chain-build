# Packer Playground 
This is a repo where I throw together packer builds 
for development purposes and blog about it. 

If you find this useful let me know on Twitter
[@techdadteddy](https://x.com/techdadteddy)

# Multichain Build Steps 

#### Build the Base Image

```bash
cd base-image
packer build packer-base.json
```

This creates an AMI with WordPress installed, named wordpress-base-<timestamp>.
 
#### Build the Enhanced Image
This "Enhanced Image" Packer template uses the base AMI to add WordPress plugins and security packages.

* Retrieve the AMI ID from the base image build (found in the Packer output or AWS Console).
* Update base_ami_id in packer-enhanced.json with the base AMI ID.

```bash
cd enhanced-image
packer build packer-enhanced.json
```

* Chaining: The second template depends on the first AMI’s ID. Automate this with a CI/CD pipeline or script to pass the AMI ID dynamically.

---

## Explanation of the Workflow

#### Trigger Events: 
*  The workflow runs on push or pull_request to the main branch, or manually via workflow_dispatch.

#### Jobs:
* build-base-image:
* * Checks out the repository.
* * Installs Packer using the hashicorp/setup-packer action.
* * Runs packer init and packer build for the base image (packer-base.json).
* * Captures the Packer output to a log file and extracts the AMI ID using grep (matches ami- followed by 17 hexadecimal characters).
* * Stores the AMI ID in the GITHUB_ENV as BASE_AMI_ID for use in the next job.
* * Uploads the Packer log as an artifact for debugging.

* build-enhanced-image:
* * Depends on build-base-image to ensure the base AMI is created first.
* * Checks out the repository and sets up Packer.
* * Runs packer init and packer build for the enhanced image, passing the BASE_AMI_ID as a Packer variable (-var "base_ami_id=$BASE_AMI_ID").
* * Uploads the Packer log as an artifact.

#### Secrets:
* **AWS_ACCESS_KEY_ID** and **AWS_SECRET_ACCESS_KEY** are retrieved from GitHub Secrets, which you must configure in your repository settings (Settings > Secrets and variables > Actions > Secrets).

#### Outputs:
* The BASE_AMI_ID is passed between jobs using GitHub Actions outputs and environment variables.

#### Artifacts:
* Logs from both builds are uploaded as artifacts to help debug failures.

---
### Setup Instructions
* Store AWS Credentials:In your GitHub repository:
* * On Github go to Settings > Secrets and variables > Actions > New repository secret.
* * Add AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY with your AWS credentials.

* Place the Workflow File:Save the above YAML as **.github/workflows/packer-build.yml** in your repo.

* Verify that base-image/packer-base.json and enhanced-image/packer-enhanced.json are in the right place respectively.
* Confirm the base_ami_id variable is defined in packer-enhanced.json

* Push to GitHub:
* * Commit and push the workflow file and Packer templates to the main branch.
* * The workflow will trigger automatically on push, or you can trigger it manually via the GitHub Actions tab.

