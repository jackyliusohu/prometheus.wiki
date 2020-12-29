1) 找出etcd相关证书，并将证书置入k8s内
etcd证书，api-server也需要载入，所以可以查看api-server相关配置，来查找etcd证书相关位置。

通过kubectl get pod -n kube-system |grep server，查看集群api-server列表

选中其中一个api-server 进行配置查看。
kubectl get pod kube-apiserver-bx-k8sarsenalmaster-01  -n kube-system -o yaml



找到了etcd的位置，接下来通过创建k8s secret的方式，将etcd证书导入到k8s内。
kubectl -n monitoring-new create secret generic etcd-certs --from-file=/etc/kubernetes/pki/etcd/ca.crt --from-file=/etc/kubernetes/pki/apiserver-etcd-client.crt --from-file=/etc/kubernetes/pki/apiserver-etcd-client.key


因为我们的promethues安装在monitoring-new命名空间下，所以我们的secret也创建在monitoring-new命名空间下。

2） 修改promethhues配置，将证书导入promethues中

对于老版本promethues（当前arsenal集群环境）,是使用deployment进行部署，配置更改如下：
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus-deployment-pro
  namespace: monitoring-new
  labels:
    app: prometheus-server-pro

spec:
  replicas: 1
  selector:
    matchLabels:
      app: prometheus-server-pro
  template:
    metadata:
      labels:
        app: prometheus-server-pro
    spec:
      nodeName: bx-k8sarsenalwork-21
      containers:
        - name: prometheus
          image: registry-img.weizhipin.com/prom/prometheus:v2.16.0
          args:
            - "--config.file=/etc/prometheus/prometheus.yml"
            - "--storage.tsdb.path=/prometheus/"
          ports:
            - containerPort: 9090
          volumeMounts:
            - name: prometheus-config-volume
              mountPath: /etc/prometheus/
            - mountPath: /etc/prometheus/secrets/etcd-certs
              name: etcd-certs
            - name: prometheus-storage-volume
              mountPath: /prometheus/
      volumes:
        - name: prometheus-config-volume
          configMap:
            defaultMode: 420
            name: prometheus-server-conf
        - name: etcd-certs
          secret:
            defaultMode: 420
            secretName: etcd-certs
        - name: prometheus-storage-volume
          #emptyDir: {}
          persistentVolumeClaim:
            claimName: prometheus-pro


对于新版本promethues(当前conductor集群),是使用promethues-operator进行部署，修改配置如下：

apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  labels:
    prometheus: k8s
  name: k8s
  namespace: monitoring
spec:
  additionalScrapeConfigs:
    key: prometheus-additional.yaml
    name: additional-configs
  alerting:
    alertmanagers:
    - name: alertmanager-main
      namespace: monitoring
      port: web
  baseImage: registry-img.weizhipin.com/prom/prometheus
  nodeSelector:
    kubernetes.io/os: linux
  podMonitorSelector: {}
  replicas: 2
  resources:
    requests:
      memory: 400Mi
  retention: 3y
  ruleSelector:
    matchLabels:
      prometheus: k8s
      role: alert-rules
  secrets:
  - etcd-certs
  securityContext:
    fsGroup: 2000
    runAsNonRoot: true
    runAsUser: 1000
  serviceAccountName: prometheus-k8s
  serviceMonitorNamespaceSelector: {}
  serviceMonitorSelector: {}
  storage:
    volumeClaimTemplate:
      metadata:
        name: prometheus-data
      spec:
        accessModes:
        - ReadWriteOnce
        resources:
          requests:
            storage: 500Gi
  version: v2.13.0

重启后，进入promethues内，查看证书是否完成导入。


3）配置etcd监控

老版本promethues(arsenal集群), 修改promethues配置，添加etcd的job

  - job_name: 'etcd'
    scheme: https
    tls_config:
      insecure_skip_verify: true
      cert_file: /etc/prometheus/secrets/etcd-certs/apiserver-etcd-client.crt
      key_file: /etc/prometheus/secrets/etcd-certs/apiserver-etcd-client.key
    static_configs:
    - targets: ['172.24.16.1:2379','172.24.16.15:2379','172.24.16.23:2379']

新版本promethues(conductor集群)，创建service,entrypoints,servicemonitor。

apiVersion: v1
kind: Endpoints
metadata:
  name: etcd-k8s
  namespace: monitoring
  labels:
    k8s-app: etcd
subsets:
  - addresses:
      - ip: 172.21.213.7 
      - ip: 172.21.213.8 
      - ip: 172.21.213.4 
    ports:
      - name: port
        port: 2379
        protocol: TCP   
---    
apiVersion: v1
kind: Service
metadata:
  annotations:
    prometheus.io/port: "2379"
    prometheus.io/scrape: "true"
  name: etcd-k8s
  namespace: monitoring
  labels:
    k8s-app: etcd
spec:
  type: ClusterIP
  clusterIP: None
  ports:
  - name: port
    port: 2379
    protocol: TCP
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: etcd-k8s
  namespace: monitoring
  labels:
    k8s-app: etcd-k8s
spec:
  endpoints:
  - port: port
    path: /metrics
    bearerTokenFile: /var/run/secrets/kubernetes.io/serviceaccount/token
    interval: 30s
    scheme: https
    honorLabels: true
    tlsConfig:
      caFile: /etc/prometheus/secrets/etcd-certs/ca.crt
      certFile: /etc/prometheus/secrets/etcd-certs/apiserver-etcd-client.crt
      keyFile: /etc/prometheus/secrets/etcd-certs/apiserver-etcd-client.key
      insecureSkipVerify: true
  jobLabel: prometheus-etcd-exporter    
  selector:
    matchLabels:
      k8s-app: etcd
    namespaceSelector:
      matchNames:
      - monitoring
---

之后，导入官方模板，https://grafana.com/grafana/dashboards/3070
便可查看etcd的相关监控了。


