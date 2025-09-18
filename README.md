markdown
# Google Cloud Platform (GCP) CLI Cheatsheet 🚀

A practical collection of essential **Google Cloud CLI** (`gcloud`, `gsutil`, `bq`) commands and automation scripts for DevOps Engineers, SREs, and Cloud Developers. Designed to boost productivity and simplify daily workflows on Google Cloud.

---

## 📚 Table of Contents
- [Installation & Setup](#-installation--setup)
- [Core Concepts](#-core-concepts)
- [Compute Engine](#-compute-engine)
- [Kubernetes Engine (GKE)](#-kubernetes-engine-gke)
- [Cloud Storage](#-cloud-storage)
- [BigQuery](#-bigquery)
- [IAM & Security](#-iam--security)
- [Useful Scripts](#-useful-scripts)
- [Contributing](#-contributing)

---

## 🔧 Installation & Setup

### Install the Google Cloud SDK
```bash
# For macOS (using Homebrew)
brew install --cask google-cloud-sdk

# For Ubuntu/Debian
sudo apt-get install google-cloud-sdk

# For Windows (Download and run the installer)
# https://cloud.google.com/sdk/docs/install#windows
Initialize and Authenticate
bash
# Initialize the SDK and configure your profile
gcloud init

# Authenticate to your account
gcloud auth login

# Set your active project
gcloud config set project [PROJECT_ID]

# List your current configuration
gcloud config list

🧠 Core Concepts
Managing Configurations
Switch easily between projects and accounts.
bash
# Create a new named configuration for a different environment
gcloud config configurations create [CONFIG_NAME]

# List all configurations
gcloud config configurations list

# Switch to a specific configuration
gcloud config configurations activate [CONFIG_NAME]

🖥️ Compute Engine
Managing VM Instances
bash
# List all instances in your project across all zones
gcloud compute instances list

# Create a new VM instance
gcloud compute instances create [INSTANCE_NAME] \
    --machine-type=e2-medium \
    --zone=us-central1-a \
    --image-family=debian-11 \
    --image-project=debian-cloud

# SSH into an instance
gcloud compute ssh [INSTANCE_NAME] --zone=[ZONE]

# Stop and start an instance
gcloud compute instances stop [INSTANCE_NAME]
gcloud compute instances start [INSTANCE_NAME]

# Delete an instance
gcloud compute instances delete [INSTANCE_NAME]

🐳 Kubernetes Engine (GKE)
Cluster Management
bash
# List all clusters
gcloud container clusters list

# Get credentials for a cluster to use with kubectl
gcloud container clusters get-credentials [CLUSTER_NAME] --zone=[ZONE]

# Create a new Autopilot cluster
gcloud container clusters create-auto [CLUSTER_NAME] --region=[REGION]

# Delete a cluster
gcloud container clusters delete [CLUSTER_NAME] --zone=[ZONE]

📦 Cloud Storage
Using gsutil for Buckets and Objects
bash
# List all buckets in your project
gsutil ls

# Create a new bucket (with multi-region location)
gsutil mb -l US gs://[BUCKET_NAME]

# Copy a file to a bucket
gsutil cp [LOCAL_FILE] gs://[BUCKET_NAME]/

# Sync a local directory to a bucket (great for static websites)
gsutil rsync -r [LOCAL_DIR] gs://[BUCKET_NAME]/

# Set public access to a file
gsutil acl ch -u AllUsers:R gs://[BUCKET_NAME]/[FILE]

📊 BigQuery
Dataset and Query Operations
bash
# List all datasets in your project
bq ls

# Run a query and save results to a table
bq query --use_legacy_sql=false \
    --destination_table=[PROJECT_ID]:[DATASET].[TABLE] \
    'SELECT COUNT(*) FROM `bigquery-public-data.usa_names.usa_1910_current`'

# Export query results to Google Cloud Storage
bq extract --destination_format=CSV \
    [PROJECT_ID]:[DATASET].[TABLE] \
    gs://[BUCKET_NAME]/results.csv

🔐 IAM & Security
Managing Permissions and Service Accounts
bash
# List all service accounts in the project
gcloud iam service-accounts list

# Create a new service account
gcloud iam service-accounts create [SA_NAME] \
    --description="Description here" \
    --display-name="Display Name"

# Grant a role to a service account
gcloud projects add-iam-policy-binding [PROJECT_ID] \
    --member="serviceAccount:[SA_EMAIL]" \
    --role="roles/editor"

# Generate keys for a service account (download carefully!)
gcloud iam service-accounts keys create key.json \
    --iam-account=[SA_EMAIL]

🤖 Useful Scripts
Check the ./scripts directory in this repository for ready-to-use automation scripts, such as:
Automated backup and cleanup for Cloud Storage
GKE cluster cost optimization (preemptible node pools)
Batch operations across multiple projects

🤝 Contributing
Found a useful command or have a better way to do something? Contributions are welcome!
Fork this repository
Create your feature branch (git checkout -b feature/AmazingCommand)
Commit your changes (git commit -m 'Add some AmazingCommand')
Push to the branch (git push origin feature/AmazingCommand)
Open a Pull Request

📝 License
This project is licensed under the MIT License - see the LICENSE.md file for details.
🔗 Helpful Links
Official GCloud CLI Documentation
GCloud Command Reference
Google Cloud Free Tier
