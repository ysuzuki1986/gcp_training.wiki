### Samples
* create a wordpress cluster
  1. install kuberctl
  ```
  sudo gcloud components install kubectl
  ```
  2. get credentials
  ```
  gcloud container clusters get-credentials [cluster name] --zone asia-northeast1-a --project [project id]
  ```
  3. create deployment
  ```
  kubectl run wordpress --image=tutum/wordpress --port=80
  ```
  4. setup service
  ```
  kubectl kubectl expose deployment wordpress --type=LoadBalancer
  ```
  5. view service description
  ```
  kubectl describe services wordpress
  ```
  6. delete service and deployment
  ```
  kubectl delete services wordpress
  ```