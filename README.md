# Red Hat Developer Hub Software Templates Library

## Welcome to Software Template Library

Welcome to the Red Hat Developer Hub Software Templates Library. This repository contains a collection of software templates that platform engineers and developers can use as a learning resource for their own template development. These templates cover a wide range of technologies and frameworks, offering multiple potential starting points for your template project's needs.

> [!CAUTION]
>
> - **These templates are learning aids, they are NOT intended for production use**.
> - Templates should ONLY contain code that **you trust**. Never use someone else's template without validating, testing, and customizing for your needs!
> - These templates are NOT supported or maintained by Red Hat
> - Use of these templates is entirely at your own risk.

## Overview

### What Are Software / Golden Templates

Software / Golden Templates are pre-configured software project templates that are encapsulate *your* best practices and standards. As a developer, software templates allow you to start new projects quickly and in a way that respects your organization's software development policies and best practices. As a platform engineer is it your responsibility to create, test, and maintain your organization's templates to ensure they remain inline with your organization's best practices and security policies. As an organization, using Software Templates ensures that the software projects you create will adhere to your industry standards and organizational policies.

Each template is a code blueprint that includes predefined configurations, dependencies, libraries, and deployment procedures. Templates are intended to help you quickly set up and deploy applications whaile maintaining alignment with your preferred industry best practices and standards.

## Disclaimer

**The software templates provided in this repository are examples meant to use as a learning aid. Users MUST customize and modify these templates to fit their specific project requirements and organizational standards.**

Many of these templates are NOT maintained or updated by Red Hat, and no promise is made to do so. If using these templates, you agree to do so at your own risk and discretion and undetake any maintenance or modification required. Red Hat shall not be liable for any direct, indirect, incidental, special, exemplary, or consequential damages (including, but not limited to, procurement of substitute goods or services; loss of use, data, or profits; or business interruption) however caused and on any theory of liability, whether in contract, strict liability, or tort (including negligence or otherwise) arising in any way out of the use of these templates, even if advised of the possibility of such damage.

## How to Use Software Templates

To get started with any template, follow these steps:

- Browse the template list below and select a template that suits your needs.
- Fork that template and create your own branch.
- Customize the template to fit your specific requirements.
- Import the template into a safe Developer Hub environment (e.g. Dev. or Staging) and test it thoroughly. For detailed instructions on how to import templates in Developer Hub, refer to the [Getting Started with Developer Hub](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/blob/main/GettingStarted.md).

## Template List

Below is a table of templates along with their related tags and links to their respective directories (accurate as of the time of writing). Users should exercise discretion when using these templates.
<br> </br>

| Name | Tags 
| :-- | :-- |
[Pipeline to clone git repo, build a Docker image with Buildah](https://github.com/janus-api-idp/platform-components/tree/main/bitbucket-helm) | Helm, Kubernetes, Chart, Bitbucket
[Bootstraps a new Backstage application using Helm](https://github.com/janus-api-idp/platform-components/tree/main/backstage-helm) | Helm, Backstage, Chart
[Create A Cert-Issuer chart using Helm for Kubernetes](https://github.com/janus-api-idp/platform-components/tree/main/cert-issuer-helm) | Helm, Kubernetes, Chart, ClusterIssuer
[Create A Gitea chart using Helm for Kubernetes](https://github.com/janus-api-idp/platform-components/tree/main/gitea-helm) | Postgresql, Helm, Chart, Deployment, Kubernetes
[Create A KeyCloak chart using Helm for Kubernetes](https://github.com/janus-api-idp/platform-components/tree/main/keycloak-helm) | Keycloak, Helm, Chart, Kubernetes
[Create A Microcks chart using Helm for Kubernetes](https://github.com/janus-api-idp/platform-components/tree/main/microcks-helm) | Microcks, Helm, Chart, Kubernetes
[Create A MongoDB chart using Helm for Kubernetes](https://github.com/janus-api-idp/platform-components/tree/main/mongodb-helm) | MongoDb, Helm, Chart, Kubernetes
[Create A PostgresSql chart using Helm for Kubernetes](https://github.com/janus-api-idp/platform-components/tree/main/postgresql-helm) | Postgresql, Bitnami, Helm, Chart
[Create Certificate Manager Operator Namespace](https://github.com/janus-api-idp/platform-components/tree/main/operators/cert-manager) | Operator, OpenShift Pipeline
[Create Keycloak Operator Namespace](https://github.com/janus-api-idp/platform-components/tree/main/operators/keycloak) | Operator, OpenShift Pipeline, Keycloak
[Create Microcks Operator Namespace](https://github.com/janus-api-idp/platform-components/tree/main/operators/microcks) | Operator, OpenShift Pipeline, Microcks
[Create Openshift-Pipeline Operator Namespace](https://github.com/janus-api-idp/platform-components/tree/main/operators/openshift-pipelines) | Operator, OpenShift Pipeline
[Create a Spring Boot microservice for Catalog](https://github.com/WindTurbineInc/software-templates/tree/master/scaffolder-templates/gitlab/coolstore/catalog-spring-boot) | Java, Maven, Coolstore, Spring Boot, Demo, GitLab
[Create a Vertx microservice for Gateway](https://github.com/WindTurbineInc/software-templates/tree/master/scaffolder-templates/gitlab/coolstore/gateway-vertx) | Java, Maven, Coolstore, Demo, GitLab, Vertx
[Create a Quarkus microservice for Inventory](https://github.com/WindTurbineInc/software-templates/tree/master/scaffolder-templates/gitlab/coolstore/inventory-quarkus) | Java, Quarkus, Maven, Coolstore, Demo, GitLab
[Create a NodeJS microservice for Web app](https://github.com/WindTurbineInc/software-templates/tree/master/scaffolder-templates/gitlab/coolstore/web-nodejs) | NodeJs, Web, Coolstore, Demo, GitLab
[Create Go API backend for the Vote App](https://github.com/WindTurbineInc/software-templates/tree/master/scaffolder-templates/gitlab/vote-api-go) | ArgoCD, Go, Tekton, Vote, Backend, GitLab
[Create Python UI frontend for the Vote App](https://github.com/WindTurbineInc/software-templates/tree/master/scaffolder-templates/gitlab/vote-ui-python) | Python, Tekton, ArgoCD, Vote, Frontend, GitLab
[Create Angular SPA for Points-of-Interest Map](https://github.com/WindTurbineInc/software-templates/tree/master/scaffolder-templates/poi-map) | Typescript, Angular, Workshop
[Python application to show Gen AI with OpenShift AI](https://github.com/WindTurbineInc/software-templates/tree/master/scaffolder-templates/wheres-teddy) | Python, GenAI, Data Science, NodeJs
[Quarkus Java - Trusted Application Pipeline](https://github.com/redhat-appstudio/tssc-sample-templates/tree/main/templates/devfile-sample-code-with-quarkus-dance) | Java, sscs, sbom, acs, Quarkus
[C# .NET - Trusted Application Pipeline](https://github.com/redhat-appstudio/tssc-sample-templates/tree/main/templates/devfile-sample-dotnet60-dance) | .Net, C#, sscs, sbom, acs
[Go Runtime - Trusted Application Pipeline](https://github.com/redhat-appstudio/tssc-sample-templates/tree/main/templates/devfile-sample-dotnet60-dance) | sscs, sbom, acs, Go
[Spring Boot - Trusted Application Pipeline](https://github.com/redhat-appstudio/tssc-sample-templates/tree/main/templates/devfile-sample-java-springboot-dance) | Java, sscs, sbom, acs, Spring Boot, Maven, Rest
[Node.js Express - Trusted Application Pipeline](https://github.com/redhat-appstudio/tssc-sample-templates/tree/main/templates/devfile-sample-nodejs-dance) | sscs, sbom, acs, ubi8, NodeJs, Express
[Python - Trusted Application Pipeline](https://github.com/redhat-appstudio/tssc-sample-templates/tree/main/templates/devfile-sample-python-dance) | Python, sscs, sbom, acs, pip
[Audio to Text Application](https://github.com/redhat-ai-dev/ai-lab-template/tree/release-v0.9.x/templates/audio-to-text) | ASR, Python, AI, Whispercpp
[Chatbot Application](https://github.com/redhat-ai-dev/ai-lab-template/tree/release-v0.9.x/templates/chatbot) | AI, Python, VLLM, LLAMACPP
[Codegen Application](https://github.com/redhat-ai-dev/ai-lab-template/tree/release-v0.9.x/templates/codegen) | AI, Python, VLLM, LLAMACPP
[Object Detection Application](https://github.com/redhat-ai-dev/ai-lab-template/tree/release-v0.9.x/templates/object-detection) | AI, Python, DETR
[RAG Chatbot Application](https://github.com/redhat-ai-dev/ai-lab-template/tree/release-v0.9.x/templates/rag) | AI, Python, VLLM, LLAMACPP, RAG, Database
[Create frontend app for the workshop](https://github.com/rh-mad-workshop/coolstore-software-templates/tree/main/scaffolder-templates/frontend) | npm, Frontend, Workshop
[Create Java gateway app for the workshop](https://github.com/rh-mad-workshop/coolstore-software-templates/tree/main/scaffolder-templates/gateway) | vertx, Java, Maven, Workshop
[Create Quarkus backend app for the workshop](https://github.com/rh-mad-workshop/coolstore-software-templates/tree/main/scaffolder-templates/quarkus-backend) | Java, Quarkus, Maven, Workshop
[Create Spring Boot Backend app for the workshop](https://github.com/rh-mad-workshop/coolstore-software-templates/tree/main/scaffolder-templates/spring-backend) | Java, Spring Boot, Maven, Workshop
[Creates a Tomcat VM](https://github.com/rh-mad-workshop/coolstore-software-templates/tree/demo-vm/scaffolder-templates/tomcat-vm) | VM, Tomcat
[RHEL9 VM Medium Template](https://github.com/rh-mad-workshop/coolstore-software-templates/tree/demo-vm/scaffolder-templates/rhel9-vm-medium) | VM, Tomcat, rhel9-medium
[RHEL9 VM Large Template](https://github.com/rh-mad-workshop/coolstore-software-templates/blob/demo-vm/scaffolder-templates/rhel9-vm-large/template.yaml) | VM, Tomcat, rhel9-large
[Create a Quarkus Application](https://github.com/q-shift/backstage-playground/tree/main/locations/templates/quarkus-application) | Java, Quarkus, Maven
[Create a Quarkus application using https://code.quarkus.io](https://github.com/q-shift/qshift-templates/tree/main/qshift/templates/quarkus-application) | Java, Maven, Quarkus
[Create a Quarkus Chatbot that consumes an API](https://github.com/q-shift/backstage-playground/tree/main/locations/templates/quarkus-chatbot) | Java, Quarkus, Maven
[Create a Quarkus Application from Quickstarts](https://github.com/q-shift/backstage-playground/tree/main/locations/templates/quarkus-quickstart) | Java, Quarkus, Maven
[Create a Quarkus Rest Client Application](https://github.com/q-shift/backstage-playground/tree/main/locations/templates/quarkus-rest-client) | Java, Quarkus, Maven
[Example Node.js Template](https://github.com/q-shift/qshift-templates/tree/main/qshift/templates/nodejs-template) | Node.js, Express
[Create an Autolink Reference](https://github.com/JessicaJHee/rhdh-software-templates-temp/tree/main/templates/github/create-autolink-ref) | GitHub
[Dispatch a GitHub Action Workflow](https://github.com/JessicaJHee/rhdh-software-templates-temp/tree/main/templates/github/dispatch-github-action) | GitHub
[Create a Node.js web application in Azure DevOps](https://github.com/JessicaJHee/rhdh-software-templates-temp/tree/main/templates/nodejs-azure-app) | NodeJs, Javascript, Express
[GitHub Push template](https://github.com/idp-team/software-templates/tree/master/scaffolder-templates/github-push-template) | GitHub, Backstage, SCM
[Pull Request Action template](https://github.com/idp-team/software-templates/tree/master/scaffolder-templates/pull-request-template) | GitHub, Backstage, SCM
[Quarkus Service with ArgoCD and a Tekton Pipeline](https://github.com/idp-team/software-templates/tree/master/scaffolder-templates/quarkus-web-template) | Quarkus, Java, Maven
[Create Quarkus Backend Application for Points-of-Interest Map](https://github.com/WindTurbineInc/software-templates/tree/master/scaffolder-templates/poi-backend) | Java, Quarkus, Maven, Workshop
[Create Quarkus Gateway Application for Points-of-Interest Map](https://github.com/WindTurbineInc/software-templates/tree/master/scaffolder-templates/poi-gateway) | Java, Quarkus, Maven, Workshop
[Trigger Helm-charts-pipeline](https://github.com/idp-team/platform-iac/tree/pipeline/helm-charts-pipeline/trigger-template) | GitHub, Helm, Tekton
[Typescript Template for building GraphQL Subgraphs](https://gitlab.cee.redhat.com/app-dev-platform/backstage-software-templates/-/tree/main/templates/rhg-subgraph-template?ref_type=heads) | Dx, GraphQL, Subgraph, Typescript 
[Create a Quay repository](https://github.com/janus-idp/backstage-plugins/blob/main/plugins/quay-actions/examples/templates/01-quay-template.yaml) | Quay
[Create Java Quarkus Wind Turbine Game Template](https://github.com/WindTurbineInc/software-templates/tree/master/scaffolder-templates/quinoa-wind-turbine) | Java, Quarkus, Maven, Quinoa, Game, Demo
[Quarkus Application Patch Template](https://github.com/developer-hub-books/rhdh-book1-templates/tree/main/custom-component-patch) | Quarkus, Patch, Book
[Staged Deployment Patch Template](https://github.com/developer-hub-books/rhdh-book1-templates/tree/main/custom-deployment-patch) | Quarkus, Patch, Book, Deployment 
[Create a NestJS Service with backing PostgreSQL Database](https://github.com/developer-hub-books/rhdh-book1-templates/tree/main/nestjs-with-postgres) | NodeJs, NestJS, Postgresql, Book, Database
[Create Quarkus Service with hosted Angular Frontend](https://github.com/developer-hub-books/rhdh-book1-templates/tree/main/quarkus-with-angular) | Java, Quarkus, Quinoa, Angular, Book
[Create an Ansible Job](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/tree/main/templates/github/define-ansible-job) | Janus Idp, Ansible
[Create a Go Backend application with a CI pipeline](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/blob/main/templates/github/go-backend/template.yaml) | Go, Backend, CI Pipeline, Janus Idp
[Launch an Ansible Job within Ansible Automation Platform](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/tree/main/templates/github/launch-ansible-job) | Ansible, Janus Idp
[Create a Node.js Backend application with a CI pipeline](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/tree/main/templates/github/nodejs-backend) | NodeJs, Express, Javascript, Typescript 
[Add OBC to an existing project](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/tree/main/templates/github/obc) | Janus Idp, OBC
[Create a Quarkus Backend application with a CI pipeline](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/tree/main/templates/github/quarkus-backend) | Java, Maven, Quarkus, Janus Idp, Backend
[Register existing component to Software Catalog](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/tree/main/templates/github/register-component) | Janus Idp, GitHub
[SDLC environments Application](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/tree/main/templates/github/sdlc-app) | SDLC
[Create a Spring Boot Backend application with a CI pipeline](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/tree/main/templates/github/spring-boot-backend) | Spring Boot, Java, Maven
[Create a Techdocs sample](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/tree/main/templates/github/techdocs) | Techdocs, Documentation, Janus Idp
[Create a tekton CI Pipeline](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/tree/main/templates/github/tekton) | Tekton, CI Pipeline, Janus Idp, Backend
[Create a Python backend application in GitLab with a CI pipeline](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/tree/main/templates/gitlab/python-backend) | Python, GitLab, CI Pipeline, Backend, Flask
[Create a .NET Frontend application with a CI pipeline](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/tree/main/templates/azure/dotnet-frontend) | .Net, Frontend
[Add ArgoCD to an existing project](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/blob/main/templates/github/argocd/template.yaml) | ArgoCD
[Template for creating a backend plugin skeleton](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/tree/main/templates/create-backend-plugin) | Janus Idp, Frontend, Backend
[Create Frontend Plugin Template](https://github.com/redhat-developer/red-hat-developer-hub-software-templates/blob/main/templates/create-frontend-plugin/template.yaml) | Janus Idp, Frontend, Backend
[Create Ansible Collection Project](https://github.com/ansible/ansible-rhdh-templates/blob/main/templates/collections.yaml) | Ansible, GitHub
[Create Ansible Playbook Project](https://github.com/ansible/ansible-rhdh-templates/blob/main/templates/playbooks.yaml) | Ansible, Playbook
[App-onboard](https://github.com/idp-team/software-templates/tree/master/defaults/parameters) | Docker, SCM
[Quarkus Application Patch Template](https://github.com/developer-hub-books/rhdh-book1-templates/tree/main/custom-component-patch) | Quarkus, Patch, Book
[Staged Deployment Patch Template](https://github.com/developer-hub-books/rhdh-book1-templates/tree/main/custom-deployment-patch) | Quarkus, Patch, Book, Deployment 
[Create a NestJS Service with backing PostgreSQL Database](https://github.com/developer-hub-books/rhdh-book1-templates/tree/main/nestjs-with-postgres) | NodeJs, NestJS, Postgresql, Book, Database
[Create Quarkus Service with hosted Angular Frontend](https://github.com/developer-hub-books/rhdh-book1-templates/tree/main/quarkus-with-angular) |	Java, Quarkus, Quinoa, Angular, Book
[Create AI-Powered Application Templates](https://github.com/RHEcosystemAppEng/RHDH-templates/tree/main/scaffolder-templates) | RAG, Chatbot, OpenShift AI, Virtual Agent

## How to Contribute
You can contribute to the template library by creating a pull request for enhancements/bug-fix. If you have suggestions for additional template or improvements, open up an issue.

## Reporting Issues
Bugs should be created in the [RHDHBUGS Jira](https://redhat.atlassian.net/jira/software/c/projects/RHDHBUGS/boards/5367).
