## Get the Azure CLI

macOS: `brew install azure-cli`

Linux:

```bash
$ AZ_REPO=$(lsb_release -cs)
$ echo "deb [arch=amd64] https://packages.microsoft.com/repos/azure-cli/ $AZ_REPO main" | \
     sudo tee /etc/apt/sources.list.d/azure-cli.list
$ sudo apt-key adv --keyserver packages.microsoft.com --recv-keys 52E16F86FEE04B979B07E28DB02C46DF417A0893
$ curl -L https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -
$ sudo apt-get install apt-transport-https
$ sudo apt-get update && sudo apt-get install azure-cli
```

## Create a Resource Group and Static IP

```bash
$ az group create --name thunder --location eastus

$ az network public-ip create --name thunder --resource-group thunder --allocation-method Static --dns-name thunder
```

Edit the `thunder-deployment.yaml` to include the reserved IP.

## Create AKS Cluster and Connect

```bash
$ az aks create --resource-group thunder --name thunder --node-count 1 --generate-ssh-keys --kubernetes-version 1.8.10

$ az aks get-credentials --resource-group thunder --name thunder

# Verify that you are connected
$ kubectl get nodes
```