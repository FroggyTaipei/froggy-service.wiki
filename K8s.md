## Command

Cluster credential
```
gcloud components update kubectl
gcloud config set project $(gcp_project)
gcloud config set compute/region $(gce_region)
gcloud config set compute/zone $(gce_zone)
gcloud config set container/cluster $(gke_cluster_name)
gcloud auth login
gcloud container clusters get-credentials $(gke_cluster_name)
```

Update secret(force)
```
kubectl create secret generic environs --from-env-file .env --save-config --dry-run -o yaml | kubectl apply -f -
```

Network forwarding
```
sudo iptables -L -v -n -t -nat
```

Label roles
```
kubectl label nodes <node> kubernetes.io/role=master
```
