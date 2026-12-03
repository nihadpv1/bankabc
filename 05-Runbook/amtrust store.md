### 1. The Secret Method: Why Importing First Is Required

**Yes, the certificate must be imported into the keystore binary before creating the Secret.**

Java Virtual Machines (JVM) and ForgeRock AM cannot natively consume a raw text certificate file (`pingsms.txt`) directly as a Java truststore at runtime. A Java Truststore (`amtruststore`) is a compiled, password-protected binary database (JKS or PKCS12 format).

Therefore, if using the **Secret method**:

1. You run `keytool -importcert` on the jump host to compile `pingsms.txt` into the binary `amtruststore` file.
2. You create the OpenShift Secret containing that binary file (`oc create secret generic am-custom-truststore --from-file=amtruststore=./amtruststore`).
3. OpenShift mounts the pre-compiled binary keystore over `/home/forgerock/amtruststore` in the pod.

---

### 2. The Docker Build Method: File Placement

**Yes, place `pingsms.txt` directly in the root of the configuration profile folder, NOT inside `config/` or `services/`.**

#### Why Subfolders Like `services/` Must Be Avoided:

* **Pollution of Amster/AM Directory Profiles:** ForgeRock configuration profiles use `config/services/` and `config/realms/` strictly for Amster JSON/XML configuration artifacts (such as OAuth clients, authentication trees, and server properties). Placing raw certificate text files inside `services/` will cause Amster or configuration loaders to throw parsing syntax errors during pod initialization.
* **Path Alignment with Dockerfile:** The default `Dockerfile` copies the entire profile directory directly to `/home/forgerock/openam/`:
```dockerfile
COPY --chown=forgerock:root config-profiles/${CONFIG_PROFILE}/ /home/forgerock/openam/

```


Placing `pingsms.txt` at `config-profiles/uat-profile/pingsms.txt` ensures it lands at `/home/forgerock/openam/pingsms.txt`, matching the conditional `RUN if [ -f /home/forgerock/openam/pingsms.txt ]` instruction.

---

### Exact Directory Layout on Jump Server

Your directory structure under `pnguat/pnguat/docker/am/` should look like this:

```text
pnguat/docker/am/
├── Dockerfile                  # Modified with the conditional RUN block
└── config-profiles/
    └── uat-profile/
        ├── pingsms.txt         <-- Placed directly here (at profile root)
        └── config/
            ├── services/       <-- DO NOT touch or put certificates here
            └── ...

```

---

### Execution Steps to Build and Push

#### Step 1: Copy the Certificate to the Profile Root

From your terminal on the jump server:

```bash
cp /root/smscerts/pingsms.txt /home/pnquser/pnguat/pnguat/docker/am/config-profiles/uat-profile/pingsms.txt

```

#### Step 2: Build the Container Image

From the ForgeOps root directory:

```bash
cd /home/pnquser/pnguat/pnguat/
./bin/forgeops build am --profile uat-profile

```

#### Step 3: Tag and Push to the OpenShift Registry

```bash
podman tag am:uat-profile image-registry.openshift-image-registry.svc:5000/pnguat/am:latest-custom
podman push image-registry.openshift-image-registry.svc:5000/pnguat/am:latest-custom

```

#### Step 4: Verify Inside the Running Pod

Once OpenShift pulls the updated image:

```bash
oc exec -it $(oc get pod -n pnguat -l app.kubernetes.io/name=am -o jsonpath='{.items[0].metadata.name}') -n pnguat -- keytool -list -keystore /home/forgerock/amtruststore -storepass changeit | grep egy-sms

```


### The OpenShift Secret Pattern for AM Truststore

Managing the truststore via an **OpenShift Secret** completely decouples certificate management from container image builds. When a third-party certificate (like SMS gateways or external LDAP) expires or rotates, you only update the Secret and trigger a rolling restart—no Docker/Podman image rebuilds required.

---

### Step 1: Import the Certificate into a Keystore on Jump Server

On your jump host, create/update the `amtruststore` binary file using `pingsms.txt`:

```bash
# If extracting from a running AM pod first:
oc cp -n pnguat <am-pod-name>:/home/forgerock/amtruststore ./amtruststore

# Import the certificate into the keystore:
keytool -importcert \
  -alias egy-sms \
  -file /root/smscerts/pingsms.txt \
  -keystore ./amtruststore \
  -storepass changeit \
  -storetype JKS \
  -noprompt

# Verify the alias is present:
keytool -list -keystore ./amtruststore -storepass changeit | grep egy-sms

```

---

### Step 2: Create the Kubernetes/OpenShift Secret

Create the Secret directly in your target namespace (`pnguat`):

```bash
oc create secret generic am-custom-truststore \
  --from-file=amtruststore=./amtruststore \
  -n pnguat \
  --dry-run=client -o yaml | oc apply -f -

```

---

### Step 3: Mount the Secret into the AM Deployment / StatefulSet

In your Kustomize overlay (e.g., `kustomize/overlay/pnguat/am.yaml` or Deployment patch):

1. Define a `volume` pointing to `am-custom-truststore`.


2. Add a `volumeMount` with `subPath` to overlay `/home/forgerock/amtruststore` cleanly without wiping surrounding directory contents.



```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: am
  namespace: pnguat
spec:
  template:
    spec:
      containers:
        - name: am
          volumeMounts:
            - name: am-truststore-volume
              mountPath: /home/forgerock/amtruststore
              subPath: amtruststore
              readOnly: true
      volumes:
        - name: am-truststore-volume
          secret:
            secretName: am-custom-truststore

```

---

### Step 4: Apply and Restart

Apply your updated overlay and trigger a rolling restart:

```bash
oc apply -k kustomize/overlay/pnguat/
oc rollout restart deployment/am -n pnguat

```

---

### Step 5: Verification

Verify the newly spun-up AM pod loads the certificate directly from the Secret volume mount:

```bash
oc exec -it $(oc get pod -n pnguat -l app.kubernetes.io/name=am -o jsonpath='{.items[0].metadata.name}') -n pnguat -- keytool -list -keystore /home/forgerock/amtruststore -storepass changeit | grep egy-sms

```





### Architectural Verdict

**Do not create a separate custom folder mapped outside the profile, and avoid a standard ConfigMap for binary keystores.**

For your handover, the cleanest and most resilient strategy is:

* **Current Best Choice for Handover:** Keep `pingsms.txt` inside the configuration profile folder (`docker/am/config-profiles/uat-profile/`) and let the conditional `RUN if [ -f ... ]` block bake it into the image during `forgeops build`.


* **Long-Term Production Choice:** Use an **OpenShift Secret** (not a ConfigMap) mounted dynamically if you want certificate rotations decoupled from container rebuilds.



---

### Why Creating an Arbitrary Folder Outside the Profile is an Anti-Pattern

If you create a separate folder (e.g., `docker/am/custom-certs/pingsms.txt`) and modify the build instructions to map it:

1. **Breaks the Standard ForgeOps Pattern:** ForgeOps tooling is purpose-built to package the profile directory (`config-profiles/<profile-name>/`) as the single source of truth for runtime configurations. Creating auxiliary sidecar folders confuses other engineers who expect everything under the profile.


2. **Build Context Clutter:** Every custom directory mapped into the Docker build context adds manual overhead and requires maintenance across git branches (UAT vs. Prod vs. DR).


3. **Redundant:** The Dockerfile *already* executes:
```dockerfile
COPY --chown=forgerock:root config-profiles/${CONFIG_PROFILE}/ /home/forgerock/openam/

```


Placing the cert inside the profile directory leverages existing automation with zero extra paths or custom copy commands needed.

---

### Docker Build vs. ConfigMap vs. Secret

| Strategy | Permanence on Pod Restart | Handover Complexity | Certification Rotation Workflow | Fit for this Scenario |
| --- | --- | --- | --- | --- |
| **Bake via Profile in Docker Build** | **100% Persistent**<br> | **Lowest.** Colleague only runs `./bin/forgeops build am --profile uat-profile`.

 | Requires an image rebuild and rolling update when cert expires.

 | **Best for immediate handover** |
| **Mount via OpenShift Secret** | **100% Persistent**<br> | **Moderate.** Requires managing a Secret object, volume mount, and `-Djavax.net.ssl.trustStore` in `JAVA_OPTS`.

 | Cert rotation happens dynamically at runtime via Secret updates without touching images.

 | **Best for enterprise production lifecycle** |
| **ConfigMap Mount** | **100% Persistent** | **High & Fragile.** | `amtruststore` is a compiled Java binary keystore (`JKS`), not plain text. ConfigMaps do not handle binary keystores natively as cleanly as Secrets. | **Not Recommended** |

---

### Final Handover Runbook for Your Colleague

Provide these exact steps to your colleague so they can complete the deployment smoothly:

#### 1. Place the Certificate

Move the certificate into the target profile directory:

```bash
cp /root/smscerts/pingsms.txt /home/pnquser/pnguat/pnguat/docker/am/config-profiles/uat-profile/pingsms.txt

```

#### 2. Confirm the Dockerfile Logic

Ensure the bottom of `pnguat/pnguat/docker/am/Dockerfile` contains the conditional check:

```dockerfile
RUN if [ -f /home/forgerock/openam/pingsms.txt ]; then \
      echo -e "\033[0;32m*** Custom certificate pingsms.txt found. Importing into truststore... ***\033[0m" && \
      keytool -importcert -alias egy-sms -file /home/forgerock/openam/pingsms.txt -keystore /home/forgerock/amtruststore -storepass changeit -storetype JKS -noprompt && \
      rm -f /home/forgerock/openam/pingsms.txt; \
    else \
      echo -e "\033[0;33m*** No custom pingsms.txt found. Skipping certificate import. ***\033[0m"; \
    fi

```

#### 3. Build the Image

```bash
cd /home/pnquser/pnguat/pnguat/
./bin/forgeops build am --profile uat-profile

```

#### 4. Tag and Push to OpenShift

```bash
podman tag am:uat-profile image-registry.openshift-image-registry.svc:5000/pnguat/am:latest-custom
podman push image-registry.openshift-image-registry.svc:5000/pnguat/am:latest-custom

```

#### 5. Verify the Running Pod

Once OpenShift pulls the updated image:

```bash
oc exec -it <new-am-pod-name> -n pnguat -- keytool -list -keystore /home/forgerock/amtruststore -storepass changeit | grep egy-sms

ARG REPO=us-docker.pkg.dev/forgeops-public/images-base/am
ARG TAG=latest

FROM ${REPO}:${TAG}

ARG CONFIG_PROFILE=default
RUN echo "\033[0;36m*** Building '${CONFIG_PROFILE}' profile ***\033[0m"
COPY  --chown=forgerock:root config-profiles/${CONFIG_PROFILE}/ /home/forgerock/openam/

COPY --chown=forgerock:root *.sh /home/forgerock/

RUN mkdir -p /home/forgerock/logging

ENV CATALINA_OPTS="${CATALINA_OPTS} -Dlogback.configurationFile=/home/forgerock/logging/logback.xml"

WORKDIR /home/forgerock

# If you want to debug PingAM uncomment these lines:
#ENV JPDA_TRANSPORT=dt_socket
#ENV JPDA_ADDRESS *:9009

# ------------------------------------------------------------------------
# Conditional Certificate Import
# Imports pingsms.txt only if present in the configuration profile.
# Prevents pipeline failures if the file is absent in future builds.
# ------------------------------------------------------------------------
RUN if [ -f /home/forgerock/openam/pingsms.txt ]; then \
      echo -e "\033[0;32m*** Custom certificate pingsms.txt found. Importing into truststore... ***\033[0m" && \
      keytool -importcert -noprompt -trustcacerts \
        -alias egy-sms \
        -file /home/forgerock/openam/pingsms.txt \
        -keystore /home/forgerock/amtruststore \
        -storepass changeit \
        -storetype JKS && \
      rm -f /home/forgerock/openam/pingsms.txt; \
    else \
      echo -e "\033[0;33m*** No custom pingsms.txt found. Skipping certificate import. ***\033[0m"; \
    fi

---

### Key Operational Rules

* **File Placement:** Ensure `pingsms.txt` is placed inside `config-profiles/<profile-name>/` (e.g., `config-profiles/uat-profile/pingsms.txt`) before executing the build.
* **Safe Clean-up:** The command automatically deletes `/home/forgerock/openam/pingsms.txt` after a successful import, preventing unnecessary flat cert files from persisting in the container filesystem.
* **Build Non-blocking:** If `pingsms.txt` is deleted or omitted later, the `else` branch executes cleanly without throwing an exit code error.



### 1. Diagnosis of the Current Failure

Based on your terminal screenshot and image registry output:

#### Issue A: Build Context Directory Error

You ran:

```bash
oc start-build am-binary-build --from-dir=./uat-profile --follow

```

* **Why it failed:** You are inside `/home/pnguser/pnguat/pnguat/docker/am/`. The directory `uat-profile` is located at `./config-profiles/uat-profile/`, not `./uat-profile`.
* **The Architecture Trap:** In OpenShift binary builds (`--from-dir`), the directory you upload **must be the root build context containing the `Dockerfile` and all referenced scripts/folders** (`docker/am/`). If you only upload the subfolder, the OpenShift build pod cannot find `Dockerfile`, `export.sh`, or `import-pem-certs.sh`.

---

#### Issue B: `oc set env` vs. Dockerfile `ARG`

You executed:

```bash
oc set env bc/am-binary-build CONFIG_PROFILE=uat-profile

```

* In your `Dockerfile`, `CONFIG_PROFILE` is defined as an **`ARG`**, not an `ENV`:
```dockerfile
ARG CONFIG_PROFILE=default

```


* `oc set env` sets runtime environment variables. To guarantee the OpenShift `dockerStrategy` passes the profile into the `ARG`, you should pass `--build-arg CONFIG_PROFILE=uat-profile` during `oc start-build`.

---

#### Issue C: Image Tag Naming Syntax

You mentioned wanting a tag like `uat-final 9.1` or `9.t`.

* **Container Tag Rules:** Docker/OCI image tags **cannot contain spaces**.
* **Existing Project Convention:** Looking at your `sudo docker images` output, your cluster follows the versioning pattern:
`am-uat-final-v9`, `am-uat-final-v8`, etc.
* Use a valid, compliant format such as:
* `am-uat-final-v9.1`
* `am-uat-final-v9.t`



---

### 2. Step-by-Step Resolution Plan

#### Step 1: Point the BuildConfig Output to Your Target ImageStream Tag

In OpenShift, the `BuildConfig` defines where the compiled image gets pushed inside the cluster's internal registry. Update the output target of `am-binary-build`:

```bash
# Set destination ImageStreamTag (e.g., am:am-uat-final-v9.1)
oc patch bc/am-binary-build -n pnguat -p '{"spec":{"output":{"to":{"kind":"ImageStreamTag","name":"am:am-uat-final-v9.1"}}}}'

```

---

#### Step 2: Execute the Binary Build from the Correct Directory

Make sure your working directory is `/home/pnguser/pnguat/pnguat/docker/am/`, then run the binary build pointing to the current directory (`.`):

```bash
cd /home/pnguser/pnguat/pnguat/docker/am/

oc start-build am-binary-build \
  --from-dir=. \
  --build-arg CONFIG_PROFILE=uat-profile \
  --follow \
  -n pnguat

```

**What happens during this execution:**

1. OpenShift archives the entire `docker/am/` folder (including `Dockerfile` and `config-profiles/uat-profile/`).
2. Streams the payload to the OpenShift build pod.
3. Injects `uat-profile` into the `ARG CONFIG_PROFILE`.
4. Executes your conditional `keytool` truststore import for `pingsms.txt`.
5. Pushes the compiled image directly to `image-registry.openshift-image-registry.svc:5000/pnguat/am:am-uat-final-v9.1`.

---

### 3. Verification Checklist

#### 1. Check ImageStream Tag Creation

```bash
oc get is am -n pnguat

```

*Verify `am-uat-final-v9.1` is listed with a valid SHA256 digest.*

#### 2. Update Your Deployment / Kustomize Manifest

Update your AM container image tag in your overlay (`kustomization.yaml` or deployment patch) to use the new tag:

```yaml
images:
  - name: am
    newName: image-registry.openshift-image-registry.svc:5000/pnguat/am
    newTag: am-uat-final-v9.1

```

#### 3. Trigger Deployment Rollout

```bash
oc rollout restart deployment/am -n pnguat

```




To copy `pingsms.txt` directly from your current jump server directory (`/root/test/smscerts/`) into the active AM pod, run the `oc cp` command:

```bash
# 1. Get the exact running AM pod name
AM_POD=$(oc get pod -n pnguat -l app=am -o jsonpath='{.items[0].metadata.name}')

# 2. Copy the file into the pod's /tmp directory
oc cp pingsms.txt ${AM_POD}:/tmp/pingsms.txt -n pnguat -c openam

```

---

### Step-by-Step Execution & Import

#### 1. Verify the File Landed in the Pod

Confirm that the certificate file is accessible inside the container:

```bash
oc exec -it ${AM_POD} -c openam -n pnguat -- ls -la /tmp/pingsms.txt

```

#### 2. Execute the Keytool Import Command

Run the import command inside the pod using `oc exec`:

```bash
oc exec -it ${AM_POD} -c openam -n pnguat -- keytool -importcert -noprompt -trustcacerts \
  -alias egy-sms \
  -file /tmp/pingsms.txt \
  -keystore /home/forgerock/amtruststore \
  -storepass changeit \
  -storetype JKS

```

#### 3. Verify the Certificate Entry

Verify that the `egy-sms` alias is present in the active truststore:

```bash
oc exec -it ${AM_POD} -c openam -n pnguat -- keytool -list \
  -keystore /home/forgerock/amtruststore \
  -storepass changeit | grep egy-sms

```

#### 4. Clean Up Temporary File

Remove the plaintext certificate file from `/tmp`:

```bash
oc exec -it ${AM_POD} -c openam -n pnguat -- rm -f /tmp/pingsms.txt

```

---

> **Operational Warning:** Copying directly via `oc cp` modifies only the pod's ephemeral layer. If this pod crashes, restarts, or is rescheduled by OpenShift, the newly imported certificate will be lost. To make it persistent without rebuilding the image, use the updated keystore to create an OpenShift Secret (`oc create secret generic am-custom-truststore --from-file=amtruststore=./amtruststore -n pnguat`) and mount it to `/home/forgerock/amtruststore` via `subPath`.





The **Secrets method** decouples certificate management from container image lifecycles. When certificates expire or rotate in the future, your team simply updates the OpenShift Secret and rolls out the deployment—no image builds required.

Your deployment manifest reveals an important architectural detail: you have a **`truststore-init`** init container alongside the main **`openam`** container. To avoid conflicts with startup scripts, the safest implementation mounts the updated keystore binary directly into the `openam` container.

---

### Step 1: Prepare the Keystore on Jump Server

Because `keytool` requires an existing binary keystore to import into, pull the current `amtruststore` out of the running AM pod, import `pingsms.txt`, and verify it.

Run these commands on your jump server:

```bash
# 1. Capture the running pod name
POD_NAME=$(oc get pod -n pnguat -l app=am -o jsonpath='{.items[0].metadata.name}')

# 2. Copy the active truststore from the pod to your current directory
oc cp pnguat/${POD_NAME}:/home/forgerock/amtruststore ./amtruststore

# 3. Import pingsms.txt into the truststore
keytool -importcert \
  -alias egy-sms \
  -file /root/smscerts/pingsms.txt \
  -keystore ./amtruststore \
  -storepass changeit \
  -storetype JKS \
  -noprompt

# 4. Verify that the alias is present in the keystore binary
keytool -list -keystore ./amtruststore -storepass changeit | grep egy-sms

```

---

### Step 2: Create the OpenShift Secret

Create the Secret containing the updated binary keystore in the `pnguat` namespace:

```bash
oc create secret generic am-custom-truststore \
  --from-file=amtruststore=./amtruststore \
  -n pnguat \
  --dry-run=client -o yaml | oc apply -f -

```

---

### Step 3: Update the AM Deployment Manifest

In your deployment overlay, wire the Secret into the `openam` container using `volumeMounts` with a `subPath`.

> **Why `subPath` is mandatory:** Mounting a secret directly to `/home/forgerock/` without `subPath` would hide all the scripts, configurations, and binaries in `/home/forgerock/`. Using `subPath: amtruststore` mounts **only** that specific file over `/home/forgerock/amtruststore`.

Here is the updated manifest with the additions marked:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: am
  namespace: pnguat
spec:
  replicas: 1
  strategy:
    type: RollingUpdate
  selector:
    matchLabels:
      app: am
  template:
    metadata:
      labels:
        app: am
    spec:
      serviceAccountName: pnguat-sa
      terminationGracePeriodSeconds: 120
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: node-role.kubernetes.io/forgerock
                    operator: Exists
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: app
                    operator: In
                    values:
                      - am
              topologyKey: kubernetes.io/hostname
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: am
      containers:
        - name: openam
          resources:
            requests:
              cpu: "1"
              memory: 2Gi
            limits:
              cpu: "2"
              memory: 4Gi
          # --- ADDED: Mount the custom keystore file ---
          volumeMounts:
            - name: am-truststore-mount
              mountPath: /home/forgerock/amtruststore
              subPath: amtruststore
              readOnly: true
      initContainers:
        - name: custom-vol-init
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
        - name: filesystem-init
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
        - name: truststore-init
          resources:
            requests:
              cpu: 100m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
      # --- ADDED: Declare the Secret volume ---
      volumes:
        - name: am-truststore-mount
          secret:
            secretName: am-custom-truststore

```

---

### Step 4: Apply and Verify

```bash
# 1. Apply the updated overlay via Kustomize (or oc apply -f)
oc apply -f <your-updated-deployment-file>.yaml -n pnguat

# 2. Wait for the new pod to reach 1/1 Running
oc rollout status deployment/am -n pnguat

# 3. Verify the certificate persists inside the newly booted pod
NEW_POD=$(oc get pod -n pnguat -l app=am -o jsonpath='{.items[0].metadata.name}')
oc exec -it ${NEW_POD} -c openam -n pnguat -- keytool -list -keystore /home/forgerock/amtruststore -storepass changeit | grep egy-sms

```

Once the command outputs `egy-sms, ... trustedCertEntry`, the certificate is mounted directly from OpenShift's etcd and will persist through any future pod restarts, crashes, or node migrations.



### The Root Cause

Your command failed with:

```text
keytool error: java.io.FileNotFoundException: /home/forgerock/amtruststore (Read-only file system)

```

Look closely at the deployment manifest you pasted earlier:

```yaml
initContainers:
  - name: truststore-init
...

```

In standard ForgeRock ForgeOps deployments, the AM pod uses the **`truststore-init`** container to assemble the Java truststore at boot time. It mounts the resulting truststore into `/home/forgerock/amtruststore` or `/var/run/secrets/...` as a **read-only volume mount** (`readOnly: true` or backed by a read-only Projected/Secret volume).

When a file inside a Linux container is mounted as `readOnly: true`, Java's `keytool` cannot write back to it. `keytool` needs to lock, rewrite, and flush the binary database on disk, which throws `FileNotFoundException (Read-only file system)`.

---

### How to Fix It (The Production Secret Method)

You do **not** run `keytool` inside the running pod. The entire purpose of the Secret method is to perform the modification on your **jump server** (where the filesystem is fully writable), wrap the resulting binary keystore in an OpenShift Secret, and mount it into the pod.

Follow these 4 exact steps:

---

#### Step 1: Copy the Truststore to Your Jump Server

Pull the current truststore file out of the AM pod onto your jump server:

```bash
AM_POD=$(oc get pod -n pnguat -l app=am -o jsonpath='{.items[0].metadata.name}')

# Copy to jump server
oc cp pnguat/${AM_POD}:/home/forgerock/amtruststore ./amtruststore -c openam

```

> **Verification:** Run `ls -l ./amtruststore` on the jump server. Ensure the file has a size greater than 0 bytes.

---

#### Step 2: Import the Certificate on the Jump Server

Now that the file is on your jump host, `keytool` has write permissions to update it:

```bash
keytool -importcert -noprompt -trustcacerts \
  -alias egy-sms \
  -file /root/test/smscerts/pingsms.txt \
  -keystore ./amtruststore \
  -storepass changeit \
  -storetype JKS

```

> **Verification:** Confirm the certificate was written into the file:
> ```bash
> keytool -list -keystore ./amtruststore -storepass changeit | grep egy-sms
> 
> ```
> 
> 
> *Expected output:* `egy-sms, <date>, trustedCertEntry`

---

#### Step 3: Create / Update the OpenShift Secret

Push the updated binary keystore file as an OpenShift Secret in your `pnguat` namespace:

```bash
oc create secret generic am-custom-truststore \
  --from-file=amtruststore=./amtruststore \
  -n pnguat \
  --dry-run=client -o yaml | oc apply -f -

```

> **Verification:** Confirm the secret exists:
> ```bash
> oc get secret am-custom-truststore -n pnguat
> 
> ```
> 
> 

---

#### Step 4: Mount the Secret via Deployment Overlay

Now, update your AM Deployment YAML so the pod loads this Secret over `/home/forgerock/amtruststore`.

Add the `volumeMounts` under the `openam` container, and declare the `volumes` at the pod template level:

```yaml
spec:
  template:
    spec:
      containers:
        - name: openam
          # ... existing resource configs ...
          volumeMounts:
            - name: custom-truststore-vol
              mountPath: /home/forgerock/amtruststore
              subPath: amtruststore
              readOnly: true
      volumes:
        - name: custom-truststore-vol
          secret:
            secretName: am-custom-truststore

```

Apply the updated manifest and trigger a rolling restart:

```bash
oc apply -f <your-deployment-file>.yaml -n pnguat
oc rollout restart deployment/am -n pnguat

```

Once the new pod reaches `1/1 Running`, verify that the mounted file holds the cert:

```bash
NEW_POD=$(oc get pod -n pnguat -l app=am -o jsonpath='{.items[0].metadata.name}')
oc exec -it ${NEW_POD} -c openam -n pnguat -- keytool -list -keystore /home/forgerock/amtruststore -storepass changeit | grep egy-sms

```

This makes the certificate fully persistent, completely survives any pod crashes or cluster restarts, and requires zero Docker image builds.



### 1. Diagnosis: What Went Wrong

1. **`keytool: command not found` on the Jump Server:**
Your jump server does not have a Java Development Kit (JDK) installed, or Java is not in your `$PATH`. `keytool` is a utility packaged with Java/JDK, not a standard Linux OS binary.
2. **Why You Cannot Run it Directly in the AM Pod:**
As you saw in your previous step, the running AM pod has `/home/forgerock/amtruststore` mounted on a **Read-only file system** (managed by ForgeOps init-containers and OpenShift volume projections). Attempting to run `keytool` directly inside the pod will always fail with `java.io.FileNotFoundException: ... (Read-only file system)`.

---

### 2. The Solution: Use the Pod's Java Runtime via a Temporary Writable Sandbox

The AM container **has Java and `keytool**`, while your jump server has a **writable disk**.

Instead of installing Java on your jump server or breaking your deployment mounts, you can execute `keytool` inside a writable scratch directory (`/tmp`) in the pod, copy the modified file back out to your jump host, and convert it into the permanent OpenShift Secret.

---

### Step-by-Step Execution Playbook

#### Step 1: Copy Both Files into the Pod's Writable `/tmp` Directory

Run these on your jump server:

```bash
AM_POD=$(oc get pod -n pnguat -l app=am -o jsonpath='{.items[0].metadata.name}')

# 1. Copy the certificate file
oc cp /root/test/smscerts/pingsms.txt pnguat/${AM_POD}:/tmp/pingsms.txt -c openam

# 2. Copy the truststore binary into /tmp (which is fully writable)
oc cp ./amtruststore pnguat/${AM_POD}:/tmp/amtruststore -c openam

```

> **Verify:**
> ```bash
> oc exec -it ${AM_POD} -c openam -n pnguat -- ls -la /tmp/amtruststore /tmp/pingsms.txt
> 
> ```
> 
> 
> *Both files must appear in `/tmp` with sizes greater than 0.*

---

#### Step 2: Run `keytool` Inside the Pod (Targeting `/tmp`)

Because `/tmp` is completely writable, `keytool` will succeed without throwing the read-only filesystem error:

```bash
oc exec -it ${AM_POD} -c openam -n pnguat -- keytool -importcert -noprompt -trustcacerts \
  -alias egy-sms \
  -file /tmp/pingsms.txt \
  -keystore /tmp/amtruststore \
  -storepass changeit \
  -storetype JKS

```

> **Verify:**
> ```bash
> oc exec -it ${AM_POD} -c openam -n pnguat -- keytool -list -keystore /tmp/amtruststore -storepass changeit | grep egy-sms
> 
> ```
> 
> 
> *Expected output: `egy-sms, ..., trustedCertEntry*`

---

#### Step 3: Copy the Updated Keystore Back to the Jump Server & Clean Up

Pull the updated keystore back to your jump host and clean up the temporary files in the pod:

```bash
# Pull the updated keystore
oc cp pnguat/${AM_POD}:/tmp/amtruststore ./amtruststore-updated -c openam

# Clean up /tmp inside the pod
oc exec -it ${AM_POD} -c openam -n pnguat -- rm -f /tmp/pingsms.txt /tmp/amtruststore

```

> **Verify:** Run `ls -lh ./amtruststore-updated` on your jump server to confirm the file exists and is intact.

---

#### Step 4: Create the OpenShift Secret

Now that you have the updated binary keystore on your jump server, create the permanent Secret in `pnguat`:

```bash
oc create secret generic am-custom-truststore \
  --from-file=amtruststore=./amtruststore-updated \
  -n pnguat \
  --dry-run=client -o yaml | oc apply -f -

```

> **Verify:**
> ```bash
> oc get secret am-custom-truststore -n pnguat
> 
> ```
> 
> 

---

#### Step 5: Mount the Secret in Your AM Deployment Manifest

Add the `volumeMounts` under the `openam` container and declare the `volumes` under the pod spec template so OpenShift mounts this file permanently over the default path:

```yaml
spec:
  template:
    spec:
      containers:
        - name: openam
          volumeMounts:
            - name: custom-truststore-vol
              mountPath: /home/forgerock/amtruststore
              subPath: amtruststore
              readOnly: true
      volumes:
        - name: custom-truststore-vol
          secret:
            secretName: am-custom-truststore

```

Apply your deployment update and trigger the rollout:

```bash
oc apply -f <your-am-deployment-overlay>.yaml -n pnguat
oc rollout restart deployment/am -n pnguat

```

Once the pod restarts, it will read the truststore with the `egy-sms` alias directly from the Secret volume mount, permanently surviving any future pod restarts or node migrations.




The import failed because the file format changed between UAT and Production, even though the `keytool` command stayed the same:

  

- **UAT (`pingsms.txt`):** The file was a plain-text **PEM / X.509 public certificate** (`-----BEGIN CERTIFICATE-----`), which is the exact format `keytool -importcert` expects.
    
- **Production (`ABCEGSMSGW.pfx`):** The client provided a **PKCS#12 (`.pfx`) binary archive**. A `.pfx` file is an encrypted container bundling a private key, a leaf certificate, and optionally intermediate/root CA certificates. Because `keytool -importcert` only accepts standalone X.509 certificates, passing a `.pfx` archive throws `java.lang.Exception: Input not an X.509 certificate`.
    

### Architectural Check Before Importing

Before converting the file, confirm how ForgeRock AM communicates with `ABCEGSMSGW`:

  

- **Standard Outbound TLS (Server Trust Only):** Vendors frequently export an entire `.pfx` bundle when you only need their **public X.509 certificate** so AM trusts the HTTPS endpoint. In this case, extract **only the public certificates** (`-nokeys`) and import them into `amtruststore`—never store a third-party private key inside a Java truststore.
    
- **Mutual TLS (`mTLS` Client Authentication):** If the SMS gateway requires AM to authenticate itself using the **client certificate and private key** inside `ABCEGSMSGW.pfx`, importing into `amtruststore` alone is not enough—AM will also need the keypair loaded into an application keystore.
    

### Step-by-Step Fix: Extract X.509 Certificates & Import into `amtruststore`

You will need the **PFX export password** from the client to read `ABCEGSMSGW.pfx`. Run these steps on your Production jump server (`prbhvspngprb`):

1. **Inspect `ABCEGSMSGW.pfx` and Extract Public X.509 Certificates** Split the leaf certificate and any bundled CA certificates into separate `.crt` files (if both are combined into one file, `keytool -importcert` only reads the first certificate and ignores the rest):
    
    Bash
    
    ```
    # 1. Inspect certificate subjects/issuers inside the PFX (enter PFX password when prompted)
    openssl pkcs12 -info -in /home/pnguserapp/ABCEGSMSGW.pfx -nokeys
    
    # 2. Extract the leaf certificate (public cert only, no private key)
    openssl pkcs12 -in /home/pnguserapp/ABCEGSMSGW.pfx -clcerts -nokeys -out /home/pnguserapp/abcegsmsgw-leaf.crt
    
    # 3. Extract any intermediate/root CA certificates (if present in the PFX)
    openssl pkcs12 -in /home/pnguserapp/ABCEGSMSGW.pfx -cacerts -nokeys -out /home/pnguserapp/abcegsmsgw-ca.crt
    
    ls -lh /home/pnguserapp/abcegsmsgw-*.crt
    ```
    
    - **Verification:** `ls -lh` must show `abcegsmsgw-leaf.crt` as non-empty (typically 1–3 KB) starting with `-----BEGIN CERTIFICATE-----`. Note whether `abcegsmsgw-ca.crt` is non-empty or `0` bytes.
        
2. **Copy the Extracted `.crt` File(s) into `/tmp` and Import into `/tmp/amtruststore`** Since `/tmp/amtruststore` is already staged inside `${AM_POD}` from your previous step, copy the extracted PEM file(s) in and run `keytool -importcert`:
    
    Bash
    
    ```
    # 1. Copy the extracted leaf cert (and CA cert if non-empty) into /tmp
    oc cp /home/pnguserapp/abcegsmsgw-leaf.crt pngprd/${AM_POD}:/tmp/abcegsmsgw-leaf.crt -c openam
    [ -s /home/pnguserapp/abcegsmsgw-ca.crt ] && oc cp /home/pnguserapp/abcegsmsgw-ca.crt pngprd/${AM_POD}:/tmp/abcegsmsgw-ca.crt -c openam
    
    # 2. Import the leaf certificate into /tmp/amtruststore
    oc exec -it ${AM_POD} -c openam -n pngprd -- keytool -importcert -noprompt -trustcacerts \
      -alias egy-sms \
      -file /tmp/abcegsmsgw-leaf.crt \
      -keystore /tmp/amtruststore \
      -storepass changeit \
      -storetype JKS
    
    # 3. Import the CA certificate if abcegsmsgw-ca.crt was non-empty
    oc exec -it ${AM_POD} -c openam -n pngprd -- sh -c '
      if [ -s /tmp/abcegsmsgw-ca.crt ]; then
        keytool -importcert -noprompt -trustcacerts \
          -alias egy-sms-ca \
          -file /tmp/abcegsmsgw-ca.crt \
          -keystore /tmp/amtruststore \
          -storepass changeit \
          -storetype JKS
      fi
    '
    
    # 4. Verify the imported alias(es) inside /tmp/amtruststore
    oc exec -it ${AM_POD} -c openam -n pngprd -- keytool -list \
      -keystore /tmp/amtruststore \
      -storepass changeit | grep egy-sms
    ```
    
    - **Verification:** `keytool -list` must output `egy-sms, <date>, trustedCertEntry` (and `egy-sms-ca` if a CA certificate was bundled in the `.pfx`).
        
3. **Pull the Updated Truststore Back, Clean Up `/tmp`, and Create the Secret** Save the compiled binary back to your jump server, remove all temporary files from `${AM_POD}`, and create `am-custom-truststore` in `pngprd`:
    
    Bash
    
    ```
    # 1. Copy updated truststore back to jump server
    oc cp pngprd/${AM_POD}:/tmp/amtruststore ./amtruststore-prd-updated -c openam
    
    # 2. Clean up /tmp inside the running pod
    oc exec -it ${AM_POD} -c openam -n pngprd -- rm -f /tmp/ABCEGSMSGW.pfx /tmp/abcegsmsgw-leaf.crt /tmp/abcegsmsgw-ca.crt /tmp/amtruststore
    
    # 3. Create the OpenShift Secret directly (no oc apply pipe)
    oc create secret generic am-custom-truststore \
      --from-file=amtruststore=./amtruststore-prd-updated \
      -n pngprd
    
    oc get secret am-custom-truststore -n pngprd
    ```
    
    - **Verification:** `oc get secret` must show `am-custom-truststore` with `TYPE: Opaque` and `DATA: 1`, ready to be mounted onto `deployment/am` via `subPath: amtruststore`.
      
      
      
      **Yes, that is completely right.** The extracted `ABCEGSMSGW.pfx` (`6.9K`, reported as `data` by `file`) is the actual binary PKCS#12 archive unpacked from the outer ZIP wrapper.

  

Run the remaining steps from your Production jump server (`prbhvspngprb`) to export the public X.509 certificate(s), compile them into your Production truststore, and create the OpenShift Secret.

### Remaining Steps to Finish Production (`pngprd`)

1. **Extract the Public X.509 Certificate(s) from the Real `.pfx`** Run `openssl pkcs12` against `/home/pnguserapp/sms-cert-extracted/ABCEGSMSGW.pfx` (enter the client's PFX password when prompted) to extract only the public certificates (`-nokeys`):
    
    Bash
    
    ```
    cd /home/pnguserapp/sms-cert-extracted
    
    # 1. Extract the server/leaf public certificate
    openssl pkcs12 -in ABCEGSMSGW.pfx -clcerts -nokeys -out abcegsmsgw-leaf.crt
    
    # 2. Extract any bundled intermediate/root CA certificate(s)
    openssl pkcs12 -in ABCEGSMSGW.pfx -cacerts -nokeys -out abcegsmsgw-ca.crt
    
    # 3. Verify the extracted leaf certificate
    openssl x509 -in abcegsmsgw-leaf.crt -noout -subject -issuer -dates
    ls -lh abcegsmsgw-*.crt
    ```
    
    _(Note: If OpenSSL 3.x throws an `unsupported` algorithm error because the PFX was exported from an older Windows Server using legacy encryption, add `-legacy` right after `openssl pkcs12`.)_
    
    - **Verification:** `openssl x509` must print `subject=`, `issuer=`, `notBefore=`, and `notAfter=` without errors, and `abcegsmsgw-leaf.crt` must be non-empty (1–3 KB).
        
2. **Import the Extracted Certificate(s) into `/tmp/amtruststore` Inside the Prod AM Pod** Re-stage a fresh copy of `/home/pnguserapp/amtruststore` into `/tmp` inside `${AM_POD}`, import the extracted `.crt` file(s), and verify the alias(es):
    
    Bash
    
    ```
    AM_POD=$(oc get pod -n pngprd -l app=am -o jsonpath='{.items[0].metadata.name}')
    
    # 1. Stage clean Prod base truststore and extracted PEM cert(s) in /tmp
    oc cp /home/pnguserapp/amtruststore pngprd/${AM_POD}:/tmp/amtruststore -c openam
    oc cp /home/pnguserapp/sms-cert-extracted/abcegsmsgw-leaf.crt pngprd/${AM_POD}:/tmp/abcegsmsgw-leaf.crt -c openam
    [ -s /home/pnguserapp/sms-cert-extracted/abcegsmsgw-ca.crt ] && \
      oc cp /home/pnguserapp/sms-cert-extracted/abcegsmsgw-ca.crt pngprd/${AM_POD}:/tmp/abcegsmsgw-ca.crt -c openam
    
    # 2. Import the leaf certificate
    oc exec -it ${AM_POD} -c openam -n pngprd -- keytool -importcert -noprompt -trustcacerts \
      -alias egy-sms \
      -file /tmp/abcegsmsgw-leaf.crt \
      -keystore /tmp/amtruststore \
      -storepass changeit \
      -storetype JKS
    
    # 3. Import the CA certificate if abcegsmsgw-ca.crt is non-empty
    oc exec -it ${AM_POD} -c openam -n pngprd -- sh -c '
      if [ -s /tmp/abcegsmsgw-ca.crt ]; then
        keytool -importcert -noprompt -trustcacerts \
          -alias egy-sms-ca \
          -file /tmp/abcegsmsgw-ca.crt \
          -keystore /tmp/amtruststore \
          -storepass changeit \
          -storetype JKS
      fi
    '
    
    # 4. Verify the imported certificate(s) inside /tmp/amtruststore
    oc exec -it ${AM_POD} -c openam -n pngprd -- keytool -list \
      -keystore /tmp/amtruststore \
      -storepass changeit | grep egy-sms
    ```
    
    - **Verification:** `keytool -list` must output `egy-sms, <date>, trustedCertEntry` (plus `egy-sms-ca` if `abcegsmsgw-ca.crt` was non-empty).
        
3. **Pull the Updated Keystore Back, Clean Up `/tmp`, and Create the Secret** Copy the compiled keystore back to `/home/pnguserapp/`, delete temporary files from the pod, and create `am-custom-truststore` directly via `oc create secret` (without piping through `oc apply`, which fails above 256 KB):
    
    Bash
    
    ```
    oc cp pngprd/${AM_POD}:/tmp/amtruststore /home/pnguserapp/amtruststore-prd-updated -c openam
    oc exec -it ${AM_POD} -c openam -n pngprd -- rm -f /tmp/ABCEGSMSGW.pfx /tmp/abcegsmsgw-leaf.crt /tmp/abcegsmsgw-ca.crt /tmp/amtruststore
    
    oc create secret generic am-custom-truststore \
      --from-file=amtruststore=/home/pnguserapp/amtruststore-prd-updated \
      -n pngprd
    
    oc get secret am-custom-truststore -n pngprd
    ```
    
    - **Verification:** `oc get secret` must show `am-custom-truststore` with `TYPE: Opaque` and `DATA: 1`.
        
4. **Mount the Secret in Prod AM Deployment and Verify Rollout** Add `volumeMounts` under `containers[name: openam]` and `volumes` under `spec.template.spec` in your `pngprd` AM Deployment manifest, then apply and restart:
    
    YAML
    
    ```
    spec:
      template:
        spec:
          containers:
            - name: openam
              volumeMounts:
                - name: custom-truststore-vol
                  mountPath: /home/forgerock/amtruststore
                  subPath: amtruststore
                  readOnly: true
          volumes:
            - name: custom-truststore-vol
              secret:
                secretName: am-custom-truststore
    ```
    
    Bash
    
    ```
    oc apply -f <your-prd-am-deployment>.yaml -n pngprd
    oc rollout restart deployment/am -n pngprd
    oc rollout status deployment/am -n pngprd
    
    for pod in $(oc get pods -n pngprd -l app=am -o jsonpath='{.items[*].metadata.name}'); do
      echo "=== $pod ==="
      oc exec "$pod" -c openam -n pngprd -- keytool -list -keystore /home/forgerock/amtruststore -storepass changeit | grep egy-sms
    done
    ```
    
    - **Verification:** Every Prod AM replica pod must reach `1/1 Running` and output `egy-sms, <date>, trustedCertEntry`.
      
      
      
      Your screenshot confirms OpenSSL 3.x on the Production jump server rejected `ABCEGSMSGW.pfx` with `Algorithm (DES-EDE3-CBC : 66) ... unsupported`. Windows Server exports `.pfx` archives using Triple-DES (`DES-EDE3-CBC`) encryption by default, which OpenSSL 3.x disables in its default provider—causing OpenSSL to abort after accepting your password and leave behind `0`-byte `.crt` files.

### Step-by-Step Fix: Extract with `-legacy` and Complete the Import

1. **Extract the Public Certificate(s) Using OpenSSL's Legacy Provider** Run `openssl pkcs12` with `-legacy` inside `/home/pnguserapp/sms-cert-extracted/` (enter the PFX password when prompted) to unlock `DES-EDE3-CBC` and export a clean X.509 certificate:
    
    Bash
    
    ```
    cd /home/pnguserapp/sms-cert-extracted
    
    # 1. Extract all public certificates using the legacy provider
    openssl pkcs12 -legacy -in ABCEGSMSGW.pfx -nokeys -out abcegsmsgw-all.pem
    
    # (If RHEL system crypto-policy still blocks the cipher, bypass openssl.cnf:)
    # OPENSSL_CONF=/dev/null openssl pkcs12 -legacy -in ABCEGSMSGW.pfx -nokeys -out abcegsmsgw-all.pem
    
    # 2. Extract the clean X.509 leaf certificate
    openssl x509 -in abcegsmsgw-all.pem -out abcegsmsgw-leaf.crt
    
    # 3. Check total certificates in the bundle and inspect the leaf cert
    grep -c "BEGIN CERTIFICATE" abcegsmsgw-all.pem
    ls -lh abcegsmsgw-leaf.crt
    openssl x509 -in abcegsmsgw-leaf.crt -noout -subject -issuer -dates
    ```
    
    - **Verification:** `ls -lh` must show `abcegsmsgw-leaf.crt` larger than `0` bytes (typically 1–3 KB), and `openssl x509` must print `subject=`, `issuer=`, and valid `notBefore`/`notAfter` dates. _(Note the number returned by `grep -c`: if it is `2` or higher, the bundle also includes intermediate/root CA certificates that should be imported alongside the leaf.)_
        
2. **Copy the Verified `.crt` into `/tmp` and Import into `/tmp/amtruststore`** Stage the clean Prod truststore and verified `abcegsmsgw-leaf.crt` inside `${AM_POD}:/tmp/`, import the certificate, and verify the alias:
    
    Bash
    
    ```
    AM_POD=$(oc get pod -n pngprd -l app=am -o jsonpath='{.items[0].metadata.name}')
    
    # 1. Stage base Prod truststore and verified leaf certificate in /tmp
    oc cp /home/pnguserapp/amtruststore pngprd/${AM_POD}:/tmp/amtruststore -c openam
    oc cp /home/pnguserapp/sms-cert-extracted/abcegsmsgw-leaf.crt pngprd/${AM_POD}:/tmp/abcegsmsgw-leaf.crt -c openam
    
    # 2. Import the certificate into /tmp/amtruststore
    oc exec -it ${AM_POD} -c openam -n pngprd -- keytool -importcert -noprompt -trustcacerts \
      -alias egy-sms \
      -file /tmp/abcegsmsgw-leaf.crt \
      -keystore /tmp/amtruststore \
      -storepass changeit \
      -storetype JKS
    
    # 3. Confirm the alias was written inside /tmp/amtruststore
    oc exec -it ${AM_POD} -c openam -n pngprd -- keytool -list \
      -keystore /tmp/amtruststore \
      -storepass changeit | grep egy-sms
    ```
    
    - **Verification:** `keytool -list` must output `egy-sms, <date>, trustedCertEntry`.
        
3. **Pull the Updated Truststore Back, Clean Up `/tmp`, and Create the Secret** Copy the compiled binary back to `/home/pnguserapp/`, remove all temporary files from `${AM_POD}`, and create `am-custom-truststore` directly via `oc create secret` (without piping through `oc apply`, which fails on files larger than 256 KB):
    
    Bash
    
    ```
    oc cp pngprd/${AM_POD}:/tmp/amtruststore /home/pnguserapp/amtruststore-prd-updated -c openam
    oc exec -it ${AM_POD} -c openam -n pngprd -- rm -f /tmp/ABCEGSMSGW.pfx /tmp/abcegsmsgw-leaf.crt /tmp/amtruststore
    
    oc create secret generic am-custom-truststore \
      --from-file=amtruststore=/home/pnguserapp/amtruststore-prd-updated \
      -n pngprd
    
    oc get secret am-custom-truststore -n pngprd
    ```
    
    - **Verification:** `oc get secret` must show `am-custom-truststore` with `TYPE: Opaque` and `DATA: 1`, ready to mount into your Prod (and DR) AM Deployment via `subPath: amtruststore`.



Starting fresh from `/home/pnguserapp/sms-cert-extractor/` on your DR jump server (`drlonvspngdrb`) is the right move. Cleaning out the earlier single-certificate files first guarantees that you build a fresh `amtruststore` from DR's active baseline and import **both** the server leaf certificate and its intermediate/root CA certificates from `abcegsmsgw-all.pem`.

  

### Complete End-to-End Walkthrough for DR (`pngdr`)

#### 1. Clean Previous Leftovers & Split All Certificates from `abcegsmsgw-all.pem`

Remove the old single-cert files and earlier `/home/pnguserapp/amtruststore` copy, then split the 7.3 KB `abcegsmsgw-all.pem` bundle into individual `.pem` files so `keytool` can import every certificate in the chain:

  

Bash

```
# 1. Remove old single-cert copies from home and extractor folder
rm -f /home/pnguserapp/abcegsmsgw-leaf.crt /home/pnguserapp/amtruststore
cd /home/pnguserapp/sms-cert-extractor
rm -f abcegsmsgw-leaf.crt sms-cert-*.pem

# 2. Split every certificate block in abcegsmsgw-all.pem into separate files
awk '/BEGIN CERTIFICATE/,/END CERTIFICATE/{ if(/BEGIN CERTIFICATE/){a++}; out="sms-cert-"a".pem"; print >out }' abcegsmsgw-all.pem

# 3. Inspect every extracted certificate (Subject, Issuer, and Expiry)
for f in sms-cert-*.pem; do
  echo "=== $f ==="
  openssl x509 -in "$f" -noout -subject -issuer -dates
done
```

- **Verification:** `ls -lh sms-cert-*.pem` lists `sms-cert-1.pem`, `sms-cert-2.pem`, etc. (typically 3–4 files), and `openssl x509` prints valid `subject=`, `issuer=`, and dates for each one without errors.
    

#### 2. Pull a Fresh Base Truststore from the DR AM Pod & Stage in `/tmp`

Clean up any leftover files in `/tmp` inside the running DR AM pod, pull a fresh copy of `/home/forgerock/amtruststore` onto the jump server, and stage both the base truststore and all split `.pem` certificates inside `/tmp`:

  

Bash

```
AM_POD=$(oc get pod -n pngdr -l app=am -o jsonpath='{.items[0].metadata.name}')
echo "DR AM Pod: ${AM_POD}"

# 1. Clean any previous /tmp files inside the DR AM pod
oc exec -it ${AM_POD} -c openam -n pngdr -- rm -f /tmp/amtruststore /tmp/abcegsmsgw-leaf.crt /tmp/sms-cert-*.pem

# 2. Pull the untouched default truststore from the DR AM pod
oc cp pngdr/${AM_POD}:/home/forgerock/amtruststore /home/pnguserapp/amtruststore-dr-base -c openam
ls -lh /home/pnguserapp/amtruststore-dr-base

# 3. Copy the clean base truststore and all split certificates into /tmp
oc cp /home/pnguserapp/amtruststore-dr-base pngdr/${AM_POD}:/tmp/amtruststore -c openam
for f in /home/pnguserapp/sms-cert-extractor/sms-cert-*.pem; do
  oc cp "$f" pngdr/${AM_POD}:/tmp/$(basename "$f") -c openam
done
```

- **Verification:** `ls -lh /home/pnguserapp/amtruststore-dr-base` shows a ~320+ KB file, and `oc exec -it ${AM_POD} -c openam -n pngdr -- ls -lh /tmp/sms-cert-*.pem /tmp/amtruststore` confirms all files are present in `/tmp`.
    

#### 3. Import All Certificates (Leaf + CAs) into `/tmp/amtruststore`

Run `keytool -importcert` for each `sms-cert-*.pem` file inside `/tmp` using a unique alias (`egy-sms-cert-1`, `egy-sms-cert-2`, etc.):

  

Bash

```
for f in /home/pnguserapp/sms-cert-extractor/sms-cert-*.pem; do
  BASE=$(basename "$f")
  ALIAS="egy-${BASE%.pem}"
  echo "Importing ${BASE} as ${ALIAS}..."
  oc exec -it ${AM_POD} -c openam -n pngdr -- keytool -importcert -noprompt -trustcacerts \
    -alias "${ALIAS}" \
    -file /tmp/${BASE} \
    -keystore /tmp/amtruststore \
    -storepass changeit \
    -storetype JKS || true
done

# Verify all imported aliases inside /tmp/amtruststore
oc exec -it ${AM_POD} -c openam -n pngdr -- keytool -list \
  -keystore /tmp/amtruststore \
  -storepass changeit | grep egy-sms
```

_(Note: If the `.pfx` included a public Root CA that Java's default `cacerts` already trusts, `keytool` will print `Certificate already exists in keystore under alias <...>` for that root cert—that is expected and means it is already trusted.)_

  

- **Verification:** `keytool -list` prints your imported aliases (`egy-sms-cert-1`, `egy-sms-cert-2`, etc.) ending with `trustedCertEntry`.
    

#### 4. Copy the Updated Truststore Back, Clean `/tmp`, and Create the Secret

Download `/tmp/amtruststore` to `/home/pnguserapp/amtruststore-dr-updated`, delete the temporary files in the pod, and create the `am-egysms-truststore` Secret directly in `pngdr` (without piping to `oc apply`, since the ~328 KB file exceeds Kubernetes' 256 KB annotation limit):

  

Bash

```
# 1. Copy the compiled truststore back to the DR jump server
oc cp pngdr/${AM_POD}:/tmp/amtruststore /home/pnguserapp/amtruststore-dr-updated -c openam
ls -lh /home/pnguserapp/amtruststore-dr-updated

# 2. Clean up /tmp inside the DR AM pod
oc exec -it ${AM_POD} -c openam -n pngdr -- rm -f /tmp/amtruststore /tmp/sms-cert-*.pem

# 3. Create the OpenShift Secret directly in pngdr
oc create secret generic am-egysms-truststore \
  --from-file=amtruststore=/home/pnguserapp/amtruststore-dr-updated \
  -n pngdr

oc get secret am-egysms-truststore -n pngdr
```

- **Verification:** `oc get secret` outputs `am-egysms-truststore` with `TYPE: Opaque` and `DATA: 1`.
    

#### 5. Mount `am-egysms-truststore` in the DR AM Deployment & Validate Syntax

Edit your DR AM Deployment overlay (e.g., `pngdr/kustomize/overlay/pngdr/am/deployment.yaml`) so `volumeMounts` sits under `- name: openam` (above `resources:`) and `volumes` sits at the bottom of `spec.template.spec` (aligned evenly with `containers:` and `initContainers:`):

  

YAML

```
      containers:
        - name: openam
          volumeMounts:
            - name: egysms-truststore-vol
              mountPath: /home/forgerock/amtruststore
              subPath: amtruststore
              readOnly: true
          resources:
            # ... existing DR requests/limits ...

      initContainers:
        # ... existing DR initContainers ...

      volumes:
        - name: egysms-truststore-vol
          secret:
            secretName: am-egysms-truststore
```

Validate the edited manifest with a server-side dry-run before applying:

  

Bash

```
oc apply -k pngdr/kustomize/overlay/pngdr/am --dry-run=server
```

- **Verification:** Output prints `deployment.apps/am configured (server dry run)` with zero YAML or schema errors.
    

#### 6. Apply, Restart DR AM, and Verify `/home/forgerock/amtruststore`

Apply the overlay, trigger a rolling restart of `deployment/am` in `pngdr`, and confirm the newly booted pod(s) read the updated truststore at `/home/forgerock/amtruststore`:

Bash

```
oc apply -k pngdr/kustomize/overlay/pngdr/am
oc rollout restart deployment/am -n pngdr
oc rollout status deployment/am -n pngdr

for pod in $(oc get pods -n pngdr -l app=am -o jsonpath='{.items[*].metadata.name}'); do
  echo "=== Verifying $pod ==="
  oc exec "$pod" -c openam -n pngdr -- keytool -list \
    -keystore /home/forgerock/amtruststore \
    -storepass changeit | grep egy-sms
done
```

- **Verification:** Every running AM pod in `pngdr` reaches `1/1 Running` and prints your `egy-sms-cert-*` `trustedCertEntry` records from `/home/forgerock/amtruststore`.
  
  
  
  
  **Your plan is spot-on.** Because `pngprd/kustomize/overlay/pngprd/am/deployment.yaml` is already configured to mount `am-egysms-truststore` onto `/home/forgerock/amtruststore` via `subPath: amtruststore`, you do **not** need to touch the Deployment YAML or re-run `oc apply -k`. You only need to replace the Secret's binary payload and trigger a rolling restart.

  

Before executing on the Production jump server (`prbhvspngprb`), keep two production guardrails in mind:

- **Build from Production's base truststore (never copy DR's binary keystore):** Even though Prod and DR share `pngprddr-root-ca`, each cluster's `amtruststore` contains local cluster CAs. Build the updated 3-certificate truststore from Production's clean `/home/pnguserapp/amtruststore` base file on `prbhvspngprb`.
    
- **Use `oc replace` instead of `oc apply`:** Because the compiled JKS binary is ~328 KB (greater than Kubernetes' 256 KB annotation limit), piping to `oc apply` will fail. Updating the Secret via `oc replace` followed by `oc rollout restart` is completely zero-downtime in Production because your Deployment uses `RollingUpdate` with `maxUnavailable: 1` across 2 replicas—OpenShift will cycle one AM pod at a time.
    

### Step-by-Step Production (`pngprd`) Update

1. **Split All 3 PEM Certificates from `ABCEGSMSGW.pfx` on the Prod Jump Server** On `prbhvspngprb`, go to `/home/pnguserapp/sms-cert-extracted/` (where your unpacked `ABCEGSMSGW.pfx` already sits), export all public certificates using OpenSSL's legacy provider, and split them into 3 individual `.pem` files:
    
    Bash
    
    ```
    cd /home/pnguserapp/sms-cert-extracted
    rm -f abcegsmsgw-leaf.crt abcegsmsgw-ca.crt sms-cert-*.pem
    
    # 1. Export all certificates from the unpacked PFX (enter PFX password when prompted)
    OPENSSL_CONF=/dev/null openssl pkcs12 -legacy -in ABCEGSMSGW.pfx -nokeys -out abcegsmsgw-all.pem
    
    # 2. Split into individual PEM files (leaf, root CA, sub CA)
    awk '/BEGIN CERTIFICATE/,/END CERTIFICATE/{ if(/BEGIN CERTIFICATE/){a++}; out="sms-cert-"a".pem"; print >out }' abcegsmsgw-all.pem
    
    # 3. Inspect all 3 extracted certificates
    for f in sms-cert-*.pem; do
      echo "=== $f ==="
      openssl x509 -in "$f" -noout -subject -issuer -dates
    done
    ```
    
    - **Verification:** Confirm `sms-cert-1.pem` (`CN=abcegsmsgw.ARABBANKING.LOCAL`), `sms-cert-2.pem` (`CN=Egypt Root CA`), and `sms-cert-3.pem` (`CN=Egypt Sub CA1`) all print valid subjects and dates.
        
2. **Stage Prod's Clean Base Truststore & All 3 `.pem` Files in `/tmp`** Use `/home/pnguserapp/amtruststore` (the untouched Prod base truststore you pulled before mounting `am-egysms-truststore`) and stage it alongside the 3 `.pem` files inside `/tmp` on one of your running Prod AM pods:
    
    Bash
    
    ```
    AM_POD=$(oc get pod -n pngprd -l app=am -o jsonpath='{.items[0].metadata.name}')
    echo "Staging in Pod: ${AM_POD}"
    
    # 1. Stage clean Prod base truststore and all 3 split PEM files in /tmp
    oc cp /home/pnguserapp/amtruststore pngprd/${AM_POD}:/tmp/amtruststore -c openam
    for i in 1 2 3; do
      oc cp /home/pnguserapp/sms-cert-extracted/sms-cert-${i}.pem pngprd/${AM_POD}:/tmp/sms-cert-${i}.pem -c openam
    done
    
    # 2. Confirm all 4 files landed in /tmp inside the container
    oc exec -it ${AM_POD} -c openam -n pngprd -- sh -c 'ls -lh /tmp/amtruststore /tmp/sms-cert-*.pem'
    ```
    
    - **Verification:** `ls -lh` inside `/tmp` lists `amtruststore` (~326 KB) and `sms-cert-1.pem`, `sms-cert-2.pem`, `sms-cert-3.pem` with non-zero sizes.
        
3. **Import All 3 Certificates, Pull the Updated Binary Back, & Clean `/tmp`** Import the leaf, Root CA, and Sub CA into `/tmp/amtruststore`, download the updated binary as `/home/pnguserapp/amtruststore-prd-full`, and remove the temporary files from the pod:
    
    Bash
    
    ```
    # 1. Import all 3 certificates into /tmp/amtruststore
    for i in 1 2 3; do
      oc exec -it ${AM_POD} -c openam -n pngprd -- keytool -importcert -noprompt -trustcacerts \
        -alias egy-sms-cert-${i} \
        -file /tmp/sms-cert-${i}.pem \
        -keystore /tmp/amtruststore \
        -storepass changeit \
        -storetype JKS
    done
    
    # 2. Verify all 3 aliases inside /tmp/amtruststore
    oc exec -it ${AM_POD} -c openam -n pngprd -- keytool -list \
      -keystore /tmp/amtruststore \
      -storepass changeit | grep egy-sms
    
    # 3. Copy updated binary back to Prod jump server and clean /tmp
    oc cp pngprd/${AM_POD}:/tmp/amtruststore /home/pnguserapp/amtruststore-prd-full -c openam
    oc exec -it ${AM_POD} -c openam -n pngprd -- rm -f /tmp/amtruststore /tmp/sms-cert-1.pem /tmp/sms-cert-2.pem /tmp/sms-cert-3.pem
    ls -lh /home/pnguserapp/amtruststore-prd-full
    ```
    
    - **Verification:** `keytool -list` prints `egy-sms-cert-1`, `egy-sms-cert-2`, and `egy-sms-cert-3` as `trustedCertEntry`, and `/home/pnguserapp/amtruststore-prd-full` appears at ~328 KB.
        
4. **Replace the Existing `am-egysms-truststore` Secret in `pngprd`** Overwrite the existing Secret's data cleanly using `oc replace` (bypassing the 256 KB annotation limit):
    
    Bash
    
    ```
    oc create secret generic am-egysms-truststore \
      --from-file=amtruststore=/home/pnguserapp/amtruststore-prd-full \
      -n pngprd \
      --dry-run=client -o yaml | oc replace -f -
    ```
    
    - **Verification:** Outputs `secret/am-egysms-truststore replaced` with zero errors.
        
5. **Trigger a Zero-Downtime Rolling Restart & Verify Both Prod Pods** Restart `deployment/am` so both Prod AM replicas pick up the updated Secret one pod at a time, then verify `/home/forgerock/amtruststore` on every replica:
    
    Bash
    
    ```
    oc rollout restart deployment/am -n pngprd
    oc rollout status deployment/am -n pngprd
    
    for pod in $(oc get pods -n pngprd -l app=am -o jsonpath='{.items[*].metadata.name}'); do
      echo "=== Verifying $pod ==="
      oc exec "$pod" -c openam -n pngprd -- keytool -list \
        -keystore /home/forgerock/amtruststore \
        -storepass changeit | grep egy-sms
    done
    ```
    
    - **Verification:** `oc rollout status` completes with `deployment "am" successfully rolled out`, and both Prod AM pods output all three `egy-sms-cert-*` entries from `/home/forgerock/amtruststore`.