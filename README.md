# Insomea Platform GitOps Solution

A comprehensive microservices platform deployed on Azure Kubernetes Service (AKS) using GitOps principles and Infrastructure as Code (IaC) with Terraform.

## 🏗️ Architecture Overview

This project implements a complete microservices architecture consisting of:

### **Microservices**
- **Client Service** - Customer management microservice (Spring Boot)
- **User Service** - User authentication and management (Spring Boot)
- **Supplier Service** - Supplier/vendor management (Spring Boot)
- **License365 Service** - Office 365 license management (Spring Boot)
- **Azure Service** - Azure resources integration (Spring Boot)

### **Frontend**
- **Insomea Frontend** - React.js web application for the platform UI

### **Infrastructure**
- **Terraform Infrastructure** - Complete Azure infrastructure provisioning
- **Kubernetes Manifests** - Container orchestration configurations
- **CI/CD Pipelines** - Azure DevOps pipelines for automated deployment

## 🛠️ Technology Stack

### Backend Services
- **Framework**: Spring Boot 3.2.3
- **Language**: Java 17
- **Database**: Azure MySQL Flexible Server
- **Authentication**: Spring Security
- **Documentation**: Spring Doc OpenAPI

### Frontend
- **Framework**: React 18.2.0
- **Styling**: Bootstrap 5.3.3
- **HTTP Client**: Axios
- **Testing**: Jest, React Testing Library

### Infrastructure & DevOps
- **Cloud Platform**: Microsoft Azure
- **Container Orchestration**: Azure Kubernetes Service (AKS)
- **Infrastructure as Code**: Terraform
- **CI/CD**: Azure DevOps Pipelines
- **Containerization**: Docker
- **GitOps**: Kubernetes manifests with automated deployment

### Azure Services Used
- Azure Kubernetes Service (AKS)
- Azure MySQL Flexible Server
- Azure Virtual Network (VNet)
- Azure Storage Account
- Azure Resource Group
- Azure Application Gateway (optional)

## 📁 Project Structure

```
├── Azure/                    # Azure integration microservice
├── Client/                   # Customer management microservice
├── Fournisseur/             # Supplier management microservice
├── License0365/             # Office 365 license microservice
├── UserMicroservice/        # User management microservice
├── InsomeaFrontend/         # React frontend application
├── HY/                      # Terraform infrastructure code
│   ├── main.tf              # Main Terraform configuration
│   ├── variables.tf         # Variable definitions
│   ├── terraform.tfvars     # Variable values
│   └── modules/             # Terraform modules
│       ├── azure_aks/       # AKS cluster module
│       ├── azure_mysql_flex/ # MySQL database module
│       ├── azure_vnet/      # Virtual network module
│       └── ...              # Other infrastructure modules
└── manifest aks/           # Kubernetes deployment manifests
    ├── azure.yaml           # Azure service deployment
    ├── client.yaml          # Client service deployment
    ├── front.yaml           # Frontend deployment
    ├── license.yaml         # License service deployment
    ├── supplier.yaml        # Supplier service deployment
    ├── user.yaml            # User service deployment
    └── mongo-*.yaml         # MongoDB deployment files
```

## 🚀 Getting Started

### Prerequisites

- Azure CLI installed and configured
- Terraform >= 1.0
- kubectl configured for your AKS cluster
- Docker Desktop
- Node.js >= 18 (for frontend)
- Java 17 (for backend services)
- Maven 3.6+ (for backend services)

### 1. Infrastructure Deployment

```bash
# Navigate to infrastructure directory
cd HY

# Initialize Terraform
terraform init

# Plan the deployment
terraform plan

# Apply the infrastructure
terraform apply
```

### 2. Configure Kubernetes Context

```bash
# Get AKS credentials
az aks get-credentials --resource-group <resource-group-name> --name <aks-cluster-name>

# Verify connection
kubectl get nodes
```

### 3. Deploy Applications

```bash
# Deploy all services to Kubernetes
cd "manifest aks"
kubectl apply -f .
```

### 4. Local Development

#### Backend Services
```bash
# For any microservice (e.g., Client)
cd Client
mvn spring-boot:run
```

#### Frontend
```bash
cd InsomeaFrontend
npm install
npm start
```

## 🐳 Docker Containerization

Each service includes a Dockerfile for containerization:

```bash
# Build individual service
cd <service-directory>
docker build -t <service-name> .

# Or use docker-compose for local development
docker-compose up
```

## ☁️ Azure Infrastructure

The Terraform configuration provisions:

- **Resource Group**: Container for all Azure resources
- **Virtual Network**: Network isolation and security
- **AKS Cluster**: Kubernetes cluster for container orchestration
- **MySQL Flexible Server**: Managed database service
- **Storage Account**: Object storage for application data
- **Application Gateway**: Load balancer and ingress controller (optional)

### Infrastructure Variables

Key variables in `terraform.tfvars`:
- `subscription_id`: Azure subscription ID
- `tenant_id`: Azure tenant ID
- `location`: Azure region
- `mysql_adminLogin`: MySQL administrator username
- `mysql_adminPass`: MySQL administrator password

## 🔄 CI/CD Pipeline

Each service includes an `azure-pipelines.yml` file for automated:
- Building Docker images
- Running tests
- Pushing to container registry
- Deploying to AKS

## 🛡️ Security Considerations

- Network segmentation with Azure VNet
- MySQL database with private endpoints
- Kubernetes RBAC for service access control
- Container image scanning in CI/CD pipeline
- Azure Key Vault integration for secrets management

## 📊 Monitoring & Observability

- Azure Monitor integration
- Application Insights for performance monitoring
- Kubernetes dashboard for cluster monitoring
- Health checks for all microservices

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Team

- **Project Type**: Final Year Project (PFE)
- **Platform**: Insomea Platform
- **Architecture**: Microservices with GitOps

## 🆘 Support

For support and questions:
1. Check the [Issues](../../issues) page
2. Review the documentation in each service directory
3. Contact the development team

## 🔗 Related Documentation

- [Azure Kubernetes Service Documentation](https://docs.microsoft.com/en-us/azure/aks/)
- [Terraform Azure Provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [React Documentation](https://reactjs.org/docs/getting-started.html)

---

**Note**: This is a production-ready microservices platform implementing modern DevOps practices with infrastructure as code, containerization, and GitOps deployment strategies.