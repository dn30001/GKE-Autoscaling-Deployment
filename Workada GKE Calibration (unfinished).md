# GCP Wokada Calibration: Deploy GKE, workloads, services, and autoscaling

### 1. Open Cloud Shell using the terminal icon in the Google Cloud console.

### 2. Configure the environment:
```
gcloud config set project <YOUR_PROJECT_ID>

gcloud config set compute/zone us-central1-a

gcloud services enable \
  container.googleapis.com \
  compute.googleapis.com
```

Check
```
gcloud config list
```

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

### 4. Connect the kubectl to GKE
```
gcloud container clusters get-credentials \
  gke-autoscaling-lab \
  --location us-central1-a
```

Verify connectivity:
```
kubectl get nodes
```

```
kubectl cluster-info
```

```
kubectl get namespaces
```

### 5. Create the deployment yaml file.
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
Apply the deployemnt:
```
kubectl apply -f php-apache-deployment.yaml
```

Check deployment:
```
kubectl get deployments
```

```
kubectl get pods -o wide
```

### 06. Create a kubectl service
```
kubectl expose deployment <#> \
  --name=<#> \
  --port=<#> \
  --target-port=<#> \
  --type=LoadBalancer
```

Check service:
```
kubectl get services
```

Check for external IP once complete:
```
kubectl get service php-apache
```

Test the application:
```
curl http://<YOUR_EXTERNAL_IP>
```

### 7. Create Horizontal Pod Autoscaler
```
kubectl autoscale deployment php-apache \
  --cpu-percent=<#> \
  --min=<#> \
  --max=<#>
```

Check HPA status:
```
kubectl get hpa
```

```
kubectl describe hpa php-apache
```

### 08. Check Metrics
```
kubectl top nodes
```

```
kubectl top pods
```

If metrics aren't immediately available, wait a minute and try again.
```
kubectl get hpa
```

### 09. Create Load Generator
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

### 10. Watch the pods scale
Open separate terminal windows:
```
kubectl get hpa php-apache --watch
```

```
kubectl get deployment php-apache -w (Separte terminal windows)
```

```
kubectl top pods
```

### 11. Monitor the nodes
Open searate terminal windows
```
kubectl get nodes -w
```

```
kubectl get pods -o wide
```

```
kubectl describe pods
```

```
gcloud container node-pools describe default-pool \
  --cluster <PROJECT_ID> \
  --location us-central1-a
```






