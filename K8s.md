## Kubectl
```
gcloud components update kubectl
gcloud config set project $(gcp_project)
gcloud config set compute/region $(gce_region)
gcloud config set compute/zone $(gce_zone)
gcloud config set container/cluster $(gke_cluster_name)
gcloud auth login
gcloud container clusters get-credentials $(gke_cluster_name)
```

## Todo
* [] 自動Rollback機制
* [x] 將k8s deploy文件加到repo當中