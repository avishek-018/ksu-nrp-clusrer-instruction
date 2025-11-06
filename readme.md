# Instructions for Running a GPU Job on KSU-NRP Cluster with NVIDIA RTX 4090
### Date: April 10, 2025
##### Author: Avishek (avishek-018)
##### Purpose: Deploy a 20-hour GPU-intensive Python job on the KSU-NRP Nautilus cluster using an NVIDIA RTX 4090.

## Prerequisites
- Docker Desktop installed.
- Access to KSU-NRP cluster (kubectl configured with ksu-nrp-cluster namespace).
- GitLab Personal Access Token (PAT) with read_registry and write_registry scopes from gitlab.nrp-nautilus.io.

## Step-by-Step Process


### 1. Login 
  Login to  https://portal.nrp-nautilus.io
   Download the config file from https://portal.nrp-nautilus.io/authConfig

### 2. Install kubectl on local machine

	Visit https://kubernetes.io/docs/tasks/tools/ and follow how to download and install kubectl

  run `kubectl` in terminal/cmd to make sure it is installed.

Now Open terminal
   
```
mkdir ~/.kube/
cp config ~/.kube/
```

### 3. To list running pods

Run
```
kubectl get pods -n ksu-nrp-cluster
```




### 4. Prepare the Dockerfile
- Create a directory (e.g., ~/gpu-image/) and navigate to it:
  ```
  mkdir ~/gpu-image
  cd ~/gpu-image
  ```
- Create a Dockerfile (filename: Dockerfile) with the following content:
```
FROM pytorch/pytorch:2.3.1-cuda11.8-cudnn8-runtime

ENV DEBIAN_FRONTEND=noninteractive \
    TZ=UTC \
    SHELL=/bin/bash


RUN apt-get update && apt-get install -y --no-install-recommends \
      git ca-certificates tzdata unzip bzip2 curl \
  && rm -rf /var/lib/apt/lists/*


ENV TINI_VERSION=v0.19.0
ADD https://github.com/krallin/tini/releases/download/${TINI_VERSION}/tini-static-amd64 /usr/local/bin/tini
RUN chmod +x /usr/local/bin/tini

RUN python -m pip install --upgrade pip setuptools wheel

RUN python -m pip install \
    jupyterlab \
    ipywidgets \
    ipykernel \
    jupyter_server \
    tqdm pillow numpy


RUN python -m pip install \
    torchvision==0.18.1 \
    bitstring==3.1.9 \
    scipy \
    matplotlib==3.8.4

WORKDIR /workspace
EXPOSE 8899

ENTRYPOINT ["/usr/local/bin/tini","--"]
CMD ["bash","-lc","jupyter lab --ip=0.0.0.0 --port=8899 --NotebookApp.token='123321' --no-browser --allow-root"]

```


### 5. Build and Push the Docker Image
- **Issue**: Building on an ARM MacBook (e.g., M1/M2) defaults to arm64, but the cluster needs amd64.
- **Solution**: Use Docker Buildx for multi-platform builds.
- Steps:
  1. Set up Buildx:
     ```
     docker buildx create --name mybuilder --use
     docker buildx inspect --bootstrap
     ```
  2. Build and load locally (to avoid push network issues):
     ```
     docker buildx build --platform linux/amd64 -t demo-gpu-image:latest --load .
     ```
  3. Verify architecture:
     ```
     docker inspect demo-gpu-image:latest | grep Architecture
     # Should output: "Architecture": "amd64"
     ```
  4. Tag and push to Nautilus registry:
     ```
     docker login gitlab-registry.nrp-nautilus.io -u <your gitlab username>
     # Use your PAT as password
     docker tag demo-gpu-image:latest gitlab-registry.nrp-nautilus.io/{your gitlab username}/demo-gpu-image:latest
     docker push gitlab-registry.nrp-nautilus.io/{your gitlab username}/demo-gpu-image:latest
     ```
  5. Confirm the push:
     ```
     docker pull gitlab-registry.nrp-nautilus.io/{your gitlab username}/demo-gpu-image:latest
     docker inspect gitlab-registry.nrp-nautilus.io/{your gitlab username}/demo-gpu-image:latest | grep Architecture
     # Should output: "Architecture": "amd64"
     ```



### 6. To submit a job
create 2 yml files: 
1 for persistent storage, and 
1 for jupyterlab with requested gpu

**get_gpu.yaml**

```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: <volume-name> # give a volume name here
  namespace: ksu-nrp-cluster
spec:
  storageClassName: rook-cephfs  # Switch to CephFS for RWX
  accessModes:
  - ReadWriteMany
  resources:
    requests:
      storage: 50Gi
```

**get_gpu.yaml**

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-gpu-deployment
  namespace: ksu-nrp-cluster
spec:
  replicas: 1
  selector:
    matchLabels:
      app: gpu-container
  template:
    metadata:
      labels:
        app: gpu-container
    spec:
      containers:
        - name: gpu-container
          image: gitlab-registry.nrp-nautilus.io/{your gitlab username}/demo-gpu-image:latest
          imagePullPolicy: Always
          command: ["/bin/bash", "-lc"]
          args:
            - >
              exec jupyter lab
              --ip=0.0.0.0
              --port=${JUPYTER_PORT}
              --no-browser
              --NotebookApp.notebook_dir=/workspace
              --allow-root
          env:
            - name: JUPYTER_TOKEN
              value: "123321"
            - name: JUPYTER_PORT
              value: "8899"
          ports:
            - name: http
              containerPort: 8899
          volumeMounts:
            - name: <volume-name>
              mountPath: /workspace
          resources:
            requests:
              cpu: "2"
              memory: "24Gi"
              nvidia.com/gpu: "1"
            limits:
              cpu: "2.1"
              memory: "24Gi"
              nvidia.com/gpu: "1"
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: nvidia.com/gpu.product
                    operator: In
                    values:
                      - NVIDIA-GeForce-RTX-4090
      volumes:
        - name: <volume-name>
          persistentVolumeClaim:
            claimName: <volume-name>
---
apiVersion: v1
kind: Service
metadata:
  name: demo-gpu-svc
  namespace: ksu-nrp-cluster
spec:
  type: ClusterIP
  selector:
    app: gpu-container
  ports:
    - name: http
      port: 8899
      targetPort: 8899
```

To run the files

```
kubectl apply -f get_volume.yaml
kubectl apply -f get_gpu.yaml
```



### 7. To access the notebook, we need port forwarding, open another terminal
list the running pods again to make sure they are running
lets say you get _demo-gpu-deployment-85f5465d5b-vprj2_

```
 kubectl port-forward demo-gpu-deployment-85f5465d5b-vprj2 8899:8899 -n ksu-nrp-cluster
```

### 8. Monitor the Job
- **Dynamic Logs**:
  ```
  kubectl logs demo-gpu-deployment-85f5465d5b-vprj2 -n ksu-nrp-cluster --follow
  # Streams output live; Ctrl+C to stop
  ```
- **Pod Status**:
  ```
  watch kubectl get pods -n ksu-nrp-cluster
  # Updates every 2s
  ```
- **Job Status**:
  ```
  kubectl get jobs -n ksu-nrp-cluster
  # Shows COMPLETIONS: 0/1 while running, 1/1 when done
  ```
- **Details**:
  ```
  kubectl describe pod demo-gpu-deployment-85f5465d5b-vprj2 -n ksu-nrp-cluster
  # Check Events for issues
  ```

### 9. Delete after you are done, or you might be banned!

- Clean up after completion:
  
  ```
  kubectl delete deployment demo-gpu-deployment -n ksu-nrp-cluster
  ```

