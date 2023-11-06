# Deployment Step
## 1. API Config file (Google Secret Manager)
Untuk menjalankan middleware diperlukan api_config yang disimpan di dalam Google Secret Manager
Buat secret version berdasarkan template api_config.conf sesuai dengan environment: [development](https://github.com/febriyanto-prasetya/test-wiki/blob/main/deploy/api_config_template/api_config.conf.development), [staging](https://github.com/febriyanto-prasetya/test-wiki/blob/main/deploy/api_config_template/api_config.conf.staging), [production](https://github.com/febriyanto-prasetya/test-wiki/blob/main/deploy/api_config_template/api_config.conf.prod).

![](https://github.com/febriyanto-prasetya/test-wiki/blob/main/deploy/wiki-assets/middleware%20gsm%20secret%20sample.png)

## 2. Google Service Account Key
2.1 Buat Google Service Account dengan minimum Role `Secret Manager Secret Accessor`.

2.2 Buat private key dengan tipe JSON untuk Service Account tersebut, file JSON tersebut nantinya akan disimpan ke dalam Kube Secrets dan akan digunakan oleh middleware sebagai authentication ke Google Secret Manager.

![](https://github.com/febriyanto-prasetya/test-wiki/blob/main/deploy/wiki-assets/gsm%20service%20account%20key.png)

## 3. Kube Namespace
Middleware dapat dideploy dengan namespace baru atau existing, untuk membuat namespace baru:

`kubectl create namespace aladin`

## 4. Kube Secrets (GSM Service Account Key)
Buat Kube Secret dari file Service Account Key JSON yang telah dibuat sebelumnya (contoh: key-b23de2b2ae9.json) dengan command berikut:

`kubectl -n aladin create secret generic google-sa-key --from-file=key-b23de2b2ae9.json`

## 5. Kube Deployments
### 5.1 Deployment manifest
Download [deployment.yml](https://github.com/febriyanto-prasetya/test-wiki/blob/main/deploy/gke/deployment.yml)

### 5.2 ENV
Isi env berikut untuk merujuk kepada Google Secret Manager yang telah kita buat sebelumnya:
* GSM_PROJECT_ID = Google Secret Manager Project ID
* GSM_SECRET_ID = Google Secret Manager Secret ID
* GSM_VERSION_ID = Google Secret Manager Version ID
Contoh:
GSM_PROJECT_ID = 99999999
GSM_SECRET_ID = middleware
GSM_VERSION_ID = 9

![](https://github.com/febriyanto-prasetya/test-wiki/blob/main/deploy/wiki-assets/gsm%20secret%20version.png)

### 5.3 Pod Resources
Sesuaikan resources requests & limits sesuai dengan kapasitas cluster.

```
...
          resources:
            requests:
              cpu: 250m
              ephemeral-storage: 1Gi
              memory: 512Mi
            limits:
              cpu: 250m
              ephemeral-storage: 1Gi
              memory: 512Mi
...
```

### 5.4 Buat Deployment
Jalankan command berikut untuk membuat deployment:

`kubectl -n aladin create -f deployment.yml`

Lihat pada menu Workload GKE, jika status OK maka middleware telah berhasil dideploy.

![](https://github.com/febriyanto-prasetya/test-wiki/blob/main/deploy/wiki-assets/gke%20workload.png)

## 6. Expose Middleware Service
Supaya middleware dapat diakses kita perlu meng-expose terlebih dahulu.

### 6.1 Service manifest
Download [service.yml](https://github.com/febriyanto-prasetya/test-wiki/blob/main/deploy/gke/service.yml)

Buat Kube Service untuk middleware dengan manifest tersebut:

`kubectl -n aladin create -f service.yml`

### 6.2 SSL Certificate manifest
Download [certs.yml](https://github.com/febriyanto-prasetya/test-wiki/blob/main/deploy/gke/certs.yml)

Buat SSL Certificate dengan Google Managed Certificate dengan manifest berikut
Pada spec domains, isikan subdomain/domain yang digunakan untuk mengakses middleware. Setelah itu buat cert dengan command berikut:

`kubectl -n aladin create -f certs.yml`

Untuk melihat status certificate dapat dilihat pada menu Google Cloud - Certificate Manager, sambil menunggu certificate selesai diprovision dan aktif dapat melakukan langkah selanjutnya.

![](https://github.com/febriyanto-prasetya/test-wiki/blob/main/deploy/wiki-assets/gcm%20certs.png)

### 6.3 HTTP to HTTPS Redirect Rule
Download [frontend-config.yml](https://github.com/febriyanto-prasetya/test-wiki/blob/main/deploy/gke/frontend-config.yml)
Jika ingin melakukan redirect setiap http request ke middleware menjadi https dapat menggunakan FrontendConfig 

`kubectl -n aladin create -f frontend-config.yml`

### 6.4 Ingress manifest
Download [ingress.yml](https://github.com/febriyanto-prasetya/test-wiki/blob/main/deploy/gke/ingress.yml)

Sebelum membuat ingress, sesuaikan beberapa field berikut:
* networking.gke.io/managed-certificates = sesuaikan dengan nama cert yang dibuat pada langkah 6.2.
* networking.gke.io/v1beta1.FrontendConfig = sesuaikan dengan nama FrontendConfig pada langkah 6.3.
* host = sesuaikan dengan nama subdomain/domain yang akan digunakan untuk mengakses middleware.

Buat ingress dengan command berikut:

`kubectl -n aladin create -f ingress.yml`

![](https://github.com/febriyanto-prasetya/test-wiki/blob/main/deploy/wiki-assets/ingress.png)