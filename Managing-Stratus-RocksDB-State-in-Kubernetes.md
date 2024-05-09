# Managing Stratus RocksDB State in Kubernetes


## Steps

### 1. Log into the Kubernetes Cluster
Ensure you have access to your Kubernetes cluster. Use the `kubectl` command to interact with your cluster.
```bash
gcloud container clusters get-credentials main-prd --zone southamerica-east1 --project infinitepay-production --internal-ip
```

### 2. Set the Working Namespace
Switch to the `stratus-production` namespace where stratus-api instances are running:
```bash
kubectl config set-context --current --namespace=stratus-production
```

### 3. Create a Snapshot of Data Volume
To create a snapshot, you must apply a VolumeSnapshot configuration. Modify the name in the metadata section to avoid name conflicts with existing snapshots:

`snapshot.yaml`
```yaml
apiVersion: snapshot.storage.k8s.io/v1
kind: VolumeSnapshot
metadata:
  name: stratus-backup  # Ensure this name is unique in your namespace
  namespace: stratus-production
spec:
  volumeSnapshotClassName: snapshot
  source:
    persistentVolumeClaimName: rocksdata-stratus-api-0
```

Apply this configuration using:
```bash
kubectl apply -f snapshot.yaml
```

### 4. Verify Snapshot Status
Check the status of the snapshot and wait until it is marked `READYTOUSE=true`:

```bash
kubectl get volumesnapshot
```
```bash
NAME                 READYTOUSE   SOURCEPVC                 SOURCESNAPSHOTCONTENT   RESTORESIZE   SNAPSHOTCLASS   SNAPSHOTCONTENT                                    CREATIONTIME   AGE
stratus-backup       true         rocksdata-stratus-api-0                           1500Gi        snapshot        snapcontent-953e17d7-4f5d-483a-9bec-7f68dec8c0c5   2d5h           2d5h
stratus-backup-new   false        rocksdata-stratus-api-0                           1500Gi        snapshot        snapcontent-953e17d7-4f5d-483a-9bec-7f68dec8c0c5   2d5h           2d5h

```

### 5. Prepare the New Persistent Volume Claim (PVC)
Once the snapshot is ready, prepare a new PVC for scaling the database. Adjust the name in the dataSource to match the snapshot created and the name of the PVC based on the pod number scaling (e.g., scaling from 1 to 2 pods):

`newvolume.yaml`
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  labels:
    app: stratus-api
  name: rocksdata-stratus-api-1  # Adjust based on the pod count
  namespace: stratus-production
spec:
  dataSource:
    name: stratus-backup  # Name of the snapshot you have created
    kind: VolumeSnapshot
    apiGroup: snapshot.storage.k8s.io
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 1500Gi
  storageClassName: premium-rwo
```

Apply this PVC using:
```bash
kubectl apply -f newvolume.yaml
```

### 6. Scale the Stateful Application
Finally, scale the number of replicas for your application to accommodate the new node:

```bash
kubectl scale statefulset stratus-api --replicas=2
```

### 7. Recreate a Specific Volume
To recreate a specific volume, such as volume "1", you need to follow a sequence of steps that involves deleting the existing Persistent Volume Claim (PVC), scaling down the application, recreating the PVC, and then scaling the application back up. These steps ensure the proper cleanup and reallocation of resources.

#### Step 1: Delete the Existing PVC
First, delete the existing PVC associated with the volume you want to recreate:
```bash
kubectl delete pvc rocksdata-stratus-api-1
````

#### Step 2: Scale pods down:
```bash
kubectl scale --replicas=1 statefulset stratus-api
```

#### Step 3: Recreate the PVC using the snapshot restore steps and scale it up once again xD