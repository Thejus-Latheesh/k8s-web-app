\# Kubernetes Web Application Deployment



Deployed an nginx web application on Kubernetes (Minikube) using declarative YAML manifests, with 3 replicated Pods exposed externally through a NodePort Service on port 30080.



\## Architecture



Deployment (3 replicas) -> 3 nginx Pods -> NodePort Service (30080) -> Browser



\## Tech Stack



\- Kubernetes (Minikube)

\- Docker Desktop

\- kubectl

\- nginx 1.27

\- Git and GitHub



\## Project Structure

k8s-web-app/

├── manifests/

│   ├── deployment.yaml

│   └── service.yaml

├── screenshots/

└── README.md



\## Prerequisites



Docker Desktop, kubectl, Minikube, Git



\## Deploy

minikube start —driver=docker

kubectl apply -f manifests/



\## Verify

kubectl get pods

kubectl get svc

minikube service web-app-service —url



\## Self-Healing Test



Deleted one Pod manually. The Deployment automatically created a replacement to keep 3 replicas running.



\## Scaling Test



Scaled the Deployment from 3 to 5 replicas and back to 3 using kubectl scale.



\## Screenshots



!\[Pods Running](screenshots/pods-running.png)

!\[Service](screenshots/service.png)

!\[Nginx Page](screenshots/nginx-page.png)

!\[Self Healing](screenshots/self-healing.png)

!\[Scaling](screenshots/scaling.png)



\## Cleanup

kubectl delete -f manifests/

minikube stop



\## What I Learned



\- Writing declarative Kubernetes manifests

\- How Deployments maintain the desired Pod count

\- Exposing apps with a NodePort Service

\- Validating cluster health with kubectl

