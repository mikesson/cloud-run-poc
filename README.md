# Cloud Run + PostgreSQL Database Sample

This repository contains a sample application demonstrating how to deploy a Cloud Run service connected to a PostgreSQL database (Cloud SQL) using Terraform for infrastructure provisioning.

## Project Structure

- `deployment-package/app/`: Contains the Flask application, Dockerfile, and deployment scripts.
- `deployment-package/infra/`: Contains the Terraform configurations to provision the GCP infrastructure.

## Prerequisites

- Google Cloud Platform (GCP) project
- `gcloud` CLI installed and authenticated
- `terraform` CLI installed

## Deployment Steps

### 1. Deploy Infrastructure via Terraform

Perform steps as per [Terraform Remote State Documentation](https://cloud.google.com/docs/terraform/resource-management/store-state).

1. Change directory to the infra folder:
   ```bash
   cd deployment-package/infra
   ```

2. Set your GCP project:
   ```bash
   gcloud config set project [your_GCP_project]
   ```
   *Also set your project ID in the `terraform.tfvars` file.*

3. Enable the Cloud Storage service:
   ```bash
   gcloud services enable storage.googleapis.com
   ```

4. Initialize Terraform:
   ```bash
   terraform init
   ```

5. **Important:** Don't apply the whole repo yet. Apply only the remote state module:
   ```bash
   terraform apply -target="module.remote-state"
   ```

6. On successful result, enable the remote state Terraform file:
   ```bash
   cp gcs-state.tf.disabled gcs-state.tf
   ```

7. Copy the storage bucket ID from the Terraform output (e.g., `... [id=324kb234kju7-bucket-tfstate]`).

8. Paste the bucket ID as the value of the key `"bucket"` into `gcs-state.tf`.

9. Run `terraform init` again to configure the Terraform backend. Terraform detects that you already have a state file locally and prompts you to copy it to the new Cloud Storage bucket. Enter `yes`.

10. Apply the rest of the infrastructure:
    ```bash
    terraform apply
    ```
    Enter `yes` when prompted.

### 2. Initialize the Database

After the database deployment and before running the application, do the following:

1. Go to the Cloud SQL page in the GCP Console, select the deployed database, then go to **Users**, and set a new password. Copy the password to your clipboard.

2. Connect to the database via `gcloud`:
   ```bash
   gcloud sql connect poll-database --user=postgres --quiet
   ```

3. Execute the following queries to initialize the tables and initial data:
   ```sql
   CREATE TABLE IF NOT EXISTS votes
   ( vote_id SERIAL NOT NULL, time_cast timestamp NOT NULL,
   candidate VARCHAR(6) NOT NULL, PRIMARY KEY (vote_id) );

   CREATE TABLE IF NOT EXISTS totals
   ( total_id SERIAL NOT NULL, candidate VARCHAR(6) NOT NULL,
   num_votes INT DEFAULT 0, PRIMARY KEY (total_id) );

   INSERT INTO totals (candidate, num_votes) VALUES ('TABS', 0);
   INSERT INTO totals (candidate, num_votes) VALUES ('SPACES', 0);
   ```

4. Enter `exit` when done.

### 3. Deploy the Cloud Run Service via Cloud Build

1. Change directory to the app folder:
   ```bash
   cd ../app
   ```

2. Export the necessary environment variables:
   ```bash
   export PROJECT_ID=[your_GCP_project]
   export REGION=europe-west3
   export CONNECTION_NAME=[DB_connection_string]
   ```

3. Enable Artifact Registry on GCP and ensure `gcr.io` routes to Artifact Registry (this can be configured in the UI).

4. Build and deploy the service:
   ```bash
   ./build-and-deploy.sh
   ```
