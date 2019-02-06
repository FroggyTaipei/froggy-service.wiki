Travis CI
```
    gcloud --quiet config set project $GOOGLE_PROJECT_ID
    gcloud --quiet config set container/cluster $CLUSTER
    gcloud --quiet config set compute/zone ${ZONE}
    gcloud --quiet container clusters get-credentials $CLUSTER

    kubectl set image deployment/${NGINX_IMAGE}-stage ${NGINX_IMAGE}-stage=gcr.io/${GOOGLE_PROJECT_ID}/${NGINX_IMAGE}:$TRAVIS_COMMIT;
    kubectl set image deployment/${API_IMAGE}-stage ${API_IMAGE}-stage=gcr.io/${GOOGLE_PROJECT_ID}/${API_IMAGE}:$TRAVIS_COMMIT;
```

## Reference
https://engineering.hexacta.com/automatic-deployment-of-multiple-docker-containers-to-google-container-engine-using-travis-e5d9e191d5ad