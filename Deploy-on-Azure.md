```bash
$ az group create --name thunder --location eastus

$ az network public-ip create --name thunder --resource-group thunder --allocation-method Static --dns-name thunder
```

Edit the `thunder-deployment.yaml` to include the reserved IP.

```bash
$ az aks create --resource-group thunder --name thunder --node-count 1 --generate-ssh-keys --kubernetes-version 1.8.10

$ az aks get-credentials --resource-group thunder --name thunder

# Verify that you are connected
$ kubectl get nodes
```