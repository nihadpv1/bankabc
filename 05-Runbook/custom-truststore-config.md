Your screenshots show two misplaced blocks in `pngprd/kustomize/overlay/pngprd/am/deployment.yaml`:

1. **`volumeMounts` was split in half:** `readOnly: true` remained dangling under `openam`, while the rest of `volumeMounts` (`egysms-truststore-vol`, `mountPath`, `subPath`) ended up at the bottom of `truststore-init`.


2. **`volumes` is still above `resources`:** Because `volumes` sits between `openam` and `resources`, YAML treats `resources` as part of the volume definition instead of the `openam` container.



### Full Syntax-Fixed `deployment.yaml`

Every existing setting (`replicas: 2`, `RollingUpdate`, `affinity`, `topologySpreadConstraints`, `resources`, and `initContainers`) is kept exactly as-is, with only `volumeMounts` restored under `openam` and `volumes` placed cleanly at the bottom of `spec.template.spec`:

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: am
  namespace: pngprd

spec:
  replicas: 2
  minReadySeconds: 30

  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 0
      maxUnavailable: 1

  selector:
    matchLabels:
      app: am

  template:
    metadata:
      labels:
        app: am

    spec:
      serviceAccountName: pngprd-sa

      terminationGracePeriodSeconds: 120

      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: node-role.kubernetes.io/pngprd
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
          volumeMounts:
            - name: egysms-truststore-vol
              mountPath: /home/forgerock/amtruststore
              subPath: amtruststore
              readOnly: true
          resources:
            requests:
              cpu: 500m
              memory: 4Gi

            limits:
              cpu: "1"
              memory: 8Gi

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

      volumes:
        - name: egysms-truststore-vol
          secret:
            secretName: am-egysms-truststore

```

---

### Fast Fix in `vi` (Without External Copy-Paste)

Because the rest of your file is already intact on the jump server, you only need to fix the bottom 30 lines in `vi pngprd/kustomize/overlay/pngprd/am/deployment.yaml`:

1. **Cut the `volumes:` block from under `openam` and paste it at the very end:**
* Put your cursor on `volumes:` (right under `readOnly: true`).
* Press **`Esc`**, type **`4dd`**, press **`Shift + G`**, and press **`p`**.
* *Verification:* `volumes:` now sits at the very bottom of the file, aligned directly under `initContainers:`, and `resources:` sits cleanly under `openam`.


2. **Move the 4 `volumeMounts:` lines from the bottom of `truststore-init` back under `openam`:**
* Move your cursor up to `volumeMounts:` (right under `truststore-init`'s `memory: 512Mi`).
* Press **`Esc`** and type **`4dd`** to cut those 4 lines.
* Move your cursor onto `- name: openam` and press **`p`** (lowercase) to paste them right below `- name: openam` and directly above `readOnly: true`.
* *Verification:* All 5 lines under `- name: openam` (`volumeMounts:`, `- name:`, `mountPath:`, `subPath:`, `readOnly: true`) line up cleanly above `resources:`.


3. **Save, Validate, and Apply:**
* Press **`Esc`**, type **`:wq`**, and press **`Enter`**.
* Run the OpenShift dry-run check before applying:



```bash
oc apply -k pngprd/kustomize/overlay/pngprd/am --dry-run=server

```

* *Verification:* Output prints `deployment.apps/am configured (server dry run)` with zero errors, confirming the file is ready for `oc apply -k pngprd/kustomize/overlay/pngprd/am`.