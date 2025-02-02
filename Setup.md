# Setting up `civic-dashboard`
I think it would be cool to have any web application we may have in the future live as microservices. You can see the entire system locally on your machine and play around with it and test it.

## Prerequisites

Before proceeding, ensure you have the following software installed on your device:

#### Necessary
- [Docker Engine](https://docs.docker.com/engine/install/) (you can try to use other contrainer runtimes, but outcomes are underfined as of yet)
- Kubernetes environment (we use the default and most easy to use which would be [minikube](https://minikube.sigs.k8s.io/docs/). Other ones are currently untested)
- [Helm](https://helm.sh/)
- [Python](https://www.python.org/)

#### Highly Recommended
While you will not necessarily need these tools, they will be used throughout the tutorial.
- [Poetry](https://python-poetry.org/)
- [k9s](https://k9scli.io/) 
- [GitHub CLI](https://cli.github.com/)
- Hardware: At least 8GB RAM (less may be used, but Elastic is very RAM hungry so outcomes are poorly documented)

## Deployment

### Start minikube
Run the following command:
```
minikube start --memory=8G --container-runtime=docker
```

If you choose to install Docker through Docker Desktop, make sure to have at least 8GB of RAM allocated to Docker, which you can adjust in the [settings](https://docs.docker.com/desktop/settings-and-maintenance/settings/). This is to avoid this error: `Exiting due to MK_USAGE: Docker Desktop has only 7837MB memory but you specified 8192MB`


### Clone github repo
using [GitHub CLI](https://cli.github.com/) run:
```
gh repo clone civic-dashboard/civic-dashboard
```
### Install Poetry packages
In the project directory, run the following command:
```
poetry install
```
### Run deployment script
Firstly, ensure that your Poetry virtual environment is sourced wherever you're going to be running this script from.
In the project directory, run the following command:
```
python civic-dashboard/scripts/deploy_local.py
```
### Validate
Ensure you see a line like this at the end of your terminal:
```
2024-12-24 23:38:50,312 - INFO - Helm deployment script completed successfully.
```
And when we go to check k9s, we see this:
![image](https://github.com/user-attachments/assets/8c657ccd-4322-4c24-8187-f0fd83aed6c2)
Notice that the state of all of the pods in the namespace `civic-dashboard` have the status "Running"? This indicates that the application is healthy. If you get to any of the red states, please refer to the [Troubleshooting](Troubleshooting) guide.

Additionally you can also run the following command to ensure that the service are passing baseline:

```
helm test civic-dashboard --namespace civic-dashboard
```

## Use
The repo currently contains a bunch of services that you can use to observe and handle the data. They are currently all tucked inside the cluster so using them will require exposing ports.





