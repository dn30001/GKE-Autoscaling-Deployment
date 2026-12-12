# GCP Workada Calibration: Deploy GKE, workloads, services, and autoscaling

Step by step walkthough to deploy a sample GKE cluster with sample workloads, services and autoscaling. Also deploy a short load BusyBox test showing autoscaling.
<br><br>

### 1. Open Cloud Shell using the terminal icon in the Google Cloud console.

### 2. Configure the environment.
```
gcloud config set project <YOUR_PROJECT_ID>

gcloud config set compute/zone us-central1-a

gcloud services enable \
  container.googleapis.com \
  compute.googleapis.com
```
<br>

Check
```
gcloud config list
```
<br><br>


### 3. Create the cluster
```
gcloud container clusters create gke-autoscaling-lab \
  --location us-central1-a \
  --num-nodes <#> \
  --machine-type e2-standard-2 \
  --enable-autoscaling \
  --min-nodes <#> \
  --max-nodes <#> \
  --enable-ip-alias \
  --release-channel regular
```
<br><br>


### 4. Connect the kubectl to GKE
```
gcloud container clusters get-credentials \
  gke-autoscaling-lab \
  --location us-central1-a
```
<br>

Verify connectivity:
```
kubectl get nodes
```
<br>

```
kubectl cluster-info
```
<br>

```
kubectl get namespaces
```
<br><br>


### 5. Create the deployment yaml file.
Use actual values for `<#>`:
```
cat << 'EOF' > php-apache-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: <#>
spec:
  replicas: <#>
  selector:
    matchLabels:
      app: <#>
  template:
    metadata:
      labels:
        app: <#>
    spec:
      containers:
        - name: <#>
          image: <#>
          ports:
            - containerPort: <#>
          resources:
            requests:
              cpu: <#>
              memory: <#>
            limits:
              cpu: "<#>"
              memory: <#>
EOF
```
<br>

Apply the deployemnt:
```
kubectl apply -f php-apache-deployment.yaml
```
<br>

Check deployment:
```
kubectl get deployments
```
<br>

```
kubectl get pods -o wide
```
<br><br>

### 06. Create a kubectl service.
Use actual values for `<#>`:
```
kubectl expose deployment <#> \
  --name=<#> \
  --port=<#> \
  --target-port=<#> \
  --type=LoadBalancer
```
<br>

Check service:
```
kubectl get services
```
<br>

Check for external IP once complete:
```
kubectl get service php-apache
```
<br>

Test the application:
```
curl http://<YOUR_EXTERNAL_IP>
```
<br><br>


### 7. Create Horizontal Pod Autoscaler
```
kubectl autoscale deployment php-apache \
  --cpu-percent=<#> \
  --min=<#> \
  --max=<#>
```
<br>

Check HPA status:
```
kubectl get hpa
```
<br>

```
kubectl describe hpa php-apache
```
<br><br>

### 08. Check Metrics.
```
kubectl top nodes
```
<br>

```
kubectl top pods
```
<br>

If metrics aren't immediately available, wait a minute and try again.
```
kubectl get hpa
```
<br><br>


### 09. Create Load Generator.
```
kubectl run load-generator \
  --image=busybox \
  --restart=Never \
  -- /bin/sh -c '
    i=0
    while [ $i -lt 20 ]; do
      (
        while true; do
          wget -q -O- http://php-apache.default.svc.cluster.local
        done
      ) &
      i=$((i+1))
    done
    wait
  '
```
<br><br>


### 10. Watch the pods scale.
Open separate terminal windows:
```
kubectl get hpa php-apache --watch
```
<br>

```
kubectl get deployment php-apache -w (Separte terminal windows)
```
<br>

```
kubectl top pods
```
<br><br>


### 11. Monitor the nodes.
Open separate terminal windows to run:
```
kubectl get nodes -w
```
<br>

```
kubectl get pods -o wide
```
<br>

```
kubectl describe pods
```
<br>

```
gcloud container node-pools describe default-pool \
  --cluster <PROJECT_ID> \
  --location us-central1-a
```
<br><br>


### 12. Stop the load generator.
```
kubectl delete pod load-generator
```
<br>

Check the HPA:
```
kubectl get hpa -w
```
<br>

Check the nodes:
```
kubectl get nodes -w
```
<br><br>


### 13. Document the results with these commmands.
```
kubectl get hpa
kubectl get deployments
kubectl get pods -o wide
kubectl get nodes
kubectl top nodes
kubectl top pods
```
<br><br>


### 14. Delete and clean up.
Delete workloads:
```
kubectl delete deployment php-apache
kubectl delete service php-apache
kubectl delete hpa php-apache
kubectl delete pod load-generator --ignore-not-found
```
<br>

Delete Cluster:
```
gcloud container clusters delete gke-autoscaling-lab \
  --location us-central1-a
```
<br>

Confirm deletion:
```
gcloud container clusters list
```
