# DevOps Project Setup

Tools used

1. Maven
2. GitHub
3. Jenkins
4. Docker
5. Kubernetes (Amazon EKS)

## Step 1 — Create EKS Management Host in AWS

Launch an Ubuntu EC2 instance in Mumbai (`ap-south-1`). We used `t3.micro` for the management host.

Connect using SSH or MobaXterm. Allow SSH port 22 from your IP.

Install AWS CLI v2 if it is not already installed.

```bash
sudo apt update
sudo apt install -y curl unzip
curl -fLo awscliv2.zip https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

Install eksctl if it is not already installed.

```bash
curl -fLo eksctl.tar.gz https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz
tar -xzf eksctl.tar.gz -C /tmp
sudo install -m 0755 /tmp/eksctl /usr/local/bin/eksctl
eksctl version
```

We install kubectl after creating EKS so its version matches the cluster. See Step 9.

## Step 2 — Create IAM role and attach it to both EC2 hosts

1. Open **IAM → Roles → Create role**.
2. Select **AWS service → EC2**.
3. Name the role `eksroleec2`.
4. Give the role the permissions needed for EKS, EC2, IAM and CloudFormation. The teacher's instructions include `AdministratorAccess`, which also covers the listed full-access policies. Use restricted permissions outside an isolated practice account.
5. Open **EC2 → Instances → select the management host → Actions → Security → Modify IAM role**. Select `eksroleec2` and update.
6. Repeat for the Jenkins server.

Check the role on each host.

```bash
aws sts get-caller-identity
```

## Step 3 — Create EKS Cluster using eksctl

Run on the management host. Check that the cluster does not already exist before creating it.

```bash
aws eks list-clusters --region ap-south-1
```

We used `c7i-flex.large` for two worker nodes.

```bash
eksctl create cluster --name akashezy-cluster --region ap-south-1 --node-type c7i-flex.large --nodes 2 --nodes-min 2 --nodes-max 2 --zones ap-south-1a,ap-south-1b
```

Wait for creation to finish. Keep the terminal open. EKS, EC2 workers and networking incur charges.

After installing kubectl in Step 9, check the nodes on the management host.

```bash
aws eks update-kubeconfig --region ap-south-1 --name akashezy-cluster
kubectl get nodes
```

Both worker nodes should show `Ready`.

## Step 4 — Jenkins Server Setup in Linux VM

Launch an Ubuntu EC2 instance for Jenkins. We used `c7i-flex.large`.

Connect using SSH or MobaXterm. Install Java 21 and Git.

```bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jdk git curl wget unzip
java -version
git --version
```

Install Jenkins LTS.

```bash
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins
```

Get the initial Jenkins password.

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

On your laptop, open an SSH tunnel. Replace the key path and public IP with your own values.

```powershell
ssh -i "your-key.pem" -L 8080:localhost:8080 ubuntu@JENKINS_PUBLIC_IP
```

Open `http://localhost:8080`, enter the password, install the suggested plugins and create the admin account. Keep the SSH tunnel open while using Jenkins.

## Step 5 — Configure Maven as a Global Tool in Jenkins

1. Open **Manage Jenkins → Tools → Maven installations → Add Maven**.
2. Set the name to `Maven-3`.
3. Check **Install automatically** and select version `3.9.9`.
4. Save.

## Step 6 — Setup Docker in Jenkins

Run on the Jenkins server.

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
sudo -u jenkins docker version
```

The Docker group grants root-level access to the host. Use this setup only for the trusted practice project.

## Step 8 — Install AWS CLI in Jenkins Server

Run on the Jenkins server if AWS CLI is not installed.

```bash
sudo apt install -y unzip
curl -fLo awscliv2.zip https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

Check access as the Jenkins user.

```bash
sudo -u jenkins -H aws sts get-caller-identity
```

## Step 9 — Install kubectl on both hosts

After EKS creation, run on the management host and the Jenkins server. These commands select a kubectl version matching the EKS Kubernetes version.

```bash
K8S_VERSION=$(aws eks describe-cluster --name akashezy-cluster --region ap-south-1 --query 'cluster.version' --output text)
KUBECTL_VERSION=$(curl -fsSL "https://dl.k8s.io/release/stable-${K8S_VERSION}.txt")
curl -fLo kubectl "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"
sudo install -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

## Step 10 — Update EKS Cluster Config in Jenkins Server

Generate the configuration for the Jenkins user on EC2-2.

```bash
sudo -u jenkins -H aws eks update-kubeconfig --region ap-south-1 --name akashezy-cluster
sudo -u jenkins -H kubectl get nodes
```

On EC2-1, check the nodes as well.

```bash
aws eks update-kubeconfig --region ap-south-1 --name akashezy-cluster
kubectl get nodes
```

Both users need an IAM role authorized to access the cluster. Two nodes should show `Ready`.

## Step 11 — Create Jenkins CI/CD Job

Use the GitHub repository `https://github.com/akashezy/maven-web-app2.git`.

Keep the project files `pom.xml`, `Dockerfile` and `k8s-deploy.yml`. In `k8s-deploy.yml`, use the image `akashezy/mavenwebapp:latest`.

In Jenkins, select **New Item → Pipeline**, name it `maven-web-app`, and select **Pipeline script**. Paste the following script.

```groovy
pipeline {
    agent any

    tools {
        maven "Maven-3"
    }

    stages {
        stage('Clone Repo') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/akashezy/maven-web-app2.git'
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Image') {
            steps {
                sh 'docker build -t akashezy/mavenwebapp .'
            }
        }

        stage('k8s deployment') {
            steps {
                sh 'kubectl apply -f k8s-deploy.yml'
            }
        }
    }
}
```

Click **Save → Build Now**.

This follows the teacher's four-stage script. The image also needs to be in Docker Hub for the EKS workers to pull it. If it is not already published, run the following on EC2-2 after the Docker build. Use your Docker Hub access token at the password prompt.

```bash
sudo -u jenkins -H docker login --username akashezy
sudo -u jenkins -H docker push akashezy/mavenwebapp:latest
```

The pods can retry pulling the image after it is published. For automatic publishing on every build, add a Docker Push stage with Jenkins credentials.

## Step 12 — Access Application in Browser

Check Kubernetes resources on EC2-1.

Run on EC2-1.

```bash
kubectl get nodes
kubectl get pods
kubectl get deployments
kubectl get services
```

The application pods should show `Running`, and `mavenwebappsvc` should have a load balancer address.

Open the `EXTERNAL-IP` hostname for `mavenwebappsvc` using HTTP.

```text
http://LOAD_BALANCER_ADDRESS/context-path/
```

Use the context path deployed by the Dockerfile. If the application is deployed as the root web application, open `/`.

## Step 13 — Delete AWS Resources After Practice

Save any work you need first. Deleting the cluster permanently removes its Kubernetes resources and worker nodes.

On EC2-1, delete the load balancer service and application, then the cluster.

```bash
kubectl delete service mavenwebappsvc --wait=true
kubectl delete deployment mavenwebappdeployment
eksctl delete cluster --name akashezy-cluster --region ap-south-1 --wait
```

Verify that the cluster is gone.

```bash
aws eks list-clusters --region ap-south-1
```

Check CloudFormation and EC2 Load Balancers for leftover project resources. In EC2, stop the two host instances if you want to keep their setup, or terminate them if you no longer need it. Stopped instances can still incur storage charges.
