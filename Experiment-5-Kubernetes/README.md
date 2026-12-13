docker build -t a1 .

docker run -d --name c1 -p 7063:80 a1

kubectl apply -f deployment.yaml

kubectl apply -f service.yaml

kubectl get deployments

kubectl get pods

kubectl scale deployment web-app-deployment --replicas=5
kubectl get pods
kubectl scale deployment web-app-deployment --replicas=2
kubectl get pods
kubectl delete pod <any ID>
kubectl get pods
kubectl get endpoints web-app-service
kubectl describe service web-app-service
