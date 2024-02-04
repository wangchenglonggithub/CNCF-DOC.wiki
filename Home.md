# 研究，基于k8s部署高可用主从分离mysql

## 概念

```
搭建一个主从复制的Mysql集群要求
- 一个主节点“Master”  多个从节点“Slave”
- 所有的写操作，只能在主节点上执行；
- 读操作可以在所有节点（主从）上执行　
- 主库变更数据，从库实时同步数据
- 重启任何服务（主从），数据不丢失
- 从节点任意能水平扩展
```

## 部署

参考k8s官方案例[[运行一个有状态的应用程序 | Kubernetes](https://kubernetes.io/zh-cn/docs/tasks/run-application/run-replicated-stateful-application/)](https://kubernetes.io/zh-cn/docs/tasks/run-application/run-replicated-stateful-application/)

### 密钥-暂未使用

```
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
  namespace: mysql-master-slave
  labels:
    app: mysql
type: Opaque
data:
  # 加密：echo -n '数据库密码' | base64
  password: xxxxxxxxxxxxxxxxxxxxxx
```

### **StorageClass**

```
---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  annotations:
    k8s.kuboard.cn/storageType: nfs_client_provisioner
  name: mysql-master-slave-two
  resourceVersion: '58443691'
parameters:
  archiveOnDelete: 'false'
# 驱动名称与- name: PROVISIONER_NAME 值一致
provisioner: nfs-mysql-master-slave-two
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer

---
# 部署驱动
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations: {}
  labels:
    app: eip-nfs-mysql-master-slave-two
  name: eip-nfs-mysql-master-slave-two
  namespace: kube-system

spec:
  progressDeadlineSeconds: 600
  replicas: 1
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      app: eip-nfs-mysql-master-slave-two
  strategy:
    type: Recreate
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: eip-nfs-mysql-master-slave-two
    spec:
      containers:
        - env:
            - name: PROVISIONER_NAME
              value: nfs-mysql-master-slave-two
            - name: NFS_SERVER
              value: 驱动镜像ip地址
            - name: NFS_PATH
              value: /home/nfs/mysql-master-slave2
             # provisioner 驱动
          image: '镜像库地址/nfs-subdir-external-provisioner:v4.0.2'
          imagePullPolicy: IfNotPresent
          name: nfs-client-provisioner
          resources: {}
          terminationMessagePath: /dev/termination-log
          terminationMessagePolicy: File
          volumeMounts:
            - mountPath: /persistentvolumes
              name: nfs-client-root
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      serviceAccount: eip-nfs-client-provisioner
      serviceAccountName: eip-nfs-client-provisioner
      terminationGracePeriodSeconds: 30
      volumes:
        - name: nfs-client-root
          persistentVolumeClaim:
            claimName: nfs-pvc-mysql-master-slave-two
```


### configMap

```
---
apiVersion: v1
data:
  master.cnf: |
    [mysqld]
    log-bin
    # skip-grant-tables
    socket= /var/run/mysqld/mysqld.sock
    # 服务端默认字符集
    character-set-server=utf8mb4
    collation-server=utf8mb4_unicode_ci
    slow_query_log=on
    slow_query_log_file=/var/lib/mysql/my-slow-m.log
    # 未使用索引的查询被记录到慢查询日志中
    log_queries_not_using_indexes=on
    long-query-time=5

    [client]
    default-character-set=utf8mb4
    socket = /var/run/mysqld/mysqld.sock


    [mysql]
    default-character-set=utf8mb4
    max_allowed_packet = 20M
  slave.cnf: |
    [mysqld]
    #  skip-grant-tables
    super-read-only
    socket= /var/run/mysqld/mysqld.sock
    character-set-server=utf8mb4
    collation-server=utf8mb4_unicode_ci
    #慢查询日志路径
    slow_query_log_file=/var/lib/mysql/my-slow-s.log
    slow_query_log = on
    #未使用索引的查询被记录到慢查询日志中
    log_queries_not_using_indexes=on
    # 慢查询时间，单位：秒
    long-query-time=5

    [client]
    # 客户端来源数据的默认字符集
    default-character-set=utf8mb4
    socket = /var/run/mysqld/mysqld.sock

    [mysql]
    # 数据库默认字符集
    default-character-set=utf8mb4
    max_allowed_packet = 20M
kind: ConfigMap
metadata:
  labels:
    app: mysql
  name: mysql
  namespace: mysql-master-slave
```



### StatefuSet

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
  namespace: mysql-master-slave
  k8s.kuboard.cn/layer: db
  labels:
    app: mysql
spec:
  selector:
    matchLabels:
      app: mysql
  serviceName: mysql
  replicas: 2 # 副本数量，集群中的数量
  template:
    metadata:
      labels:
        app: mysql
    spec:
      initContainers:
      - name: init-mysql
        image: 镜像库地址/mysql:5.7
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: 数据库密码
        command:
        - bash
        - "-c"
        - |
          set -ex
          # 从 Pod 的序号，生成 server-id
          [[ $(hostname) =~ -([0-9]+)$ ]] || exit 1
          ordinal=${BASH_REMATCH[1]}
          echo [mysqld] > /mnt/conf.d/server-id.cnf
          # 由于 server-id 不能为 0，因此给 ID 加 100 来避开它
          echo server-id=$((100 + $ordinal)) >> /mnt/conf.d/server-id.cnf
          # 如果 Pod 的序号为 0，说明它是 Master 节点，从 ConfigMap 里把 Master 的配置文件拷贝到 /mnt/conf.d 目录下
          # 否则，拷贝 ConfigMap 里的 Slave 的配置文件
          if [[ ${ordinal} -eq 0 ]]; then
            cp /mnt/config-map/master.cnf /mnt/conf.d
          else
            cp /mnt/config-map/slave.cnf /mnt/conf.d
          fi
        volumeMounts:
        # 临时卷emptyDir，数据来源于上面的各种cp不用挂载持久的
        - name: conf 
          mountPath: /mnt/conf.d
        # 这个才是真正的我们写的配置数据
        - name: config-map
          mountPath: /mnt/config-map
      - name: clone-mysql
        #image: gcr.io/google-samples/xtrabackup:1.0 （xtrabackup=2.7.3 适配mysql7.x，。mysql8.x 取找对应的xtrabackup版本和镜像）
        image: 镜像库地址/ist0ne/xtrabackup:1.0 
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: 数据库密码
        command:
        - bash
        - "-c"
        - |
          set -ex
          # 数据已经存在则跳过clone，所以clone操作只会在第一次启动时进行
          [[ -d /var/lib/mysql/mysql ]] && exit 0
          # Master 节点（序号为 0）不需要这个操作
          [[ `hostname` =~ -([0-9]+)$ ]] || exit 1
          ordinal=${BASH_REMATCH[1]}
          # 如果最后一位是0(master)则退出clone过程
          [[ $ordinal -eq 0 ]] && exit 0
          # 使用 ncat 指令，从上一个pod执行clone(binlog),xbstream为解压缩命令
          ncat --recv-only mysql-$(($ordinal-1)).mysql 3307 | xbstream -x -C /var/lib/mysql
          # 执行 --prepare，这样拷贝来的数据就可以用作恢复了
          xtrabackup --prepare --target-dir=/var/lib/mysql
        volumeMounts:
        - name: data
          mountPath: /var/lib/mysql
          subPath: mysql
        - name: conf
          mountPath: /etc/mysql/conf.d
      containers:
      - name: mysql
        image: 镜像库地址/mysql:5.7
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: 数据库密码
        ports:
        - name: mysql
          containerPort: 3306
        volumeMounts:
        # 挂载数据目录至/var/lib/mysql
        - name: data
          mountPath: /var/lib/mysql
          subPath: mysql
        - name: conf
          mountPath: /etc/mysql/conf.d
        resources:
          requests:
            cpu: 800m
            memory: 1Gi
        # 存活探针
        livenessProbe:
          exec:
            command: ["mysqladmin", "ping", "-p数据库密码"]
          initialDelaySeconds: 50
          periodSeconds: 10
          timeoutSeconds: 3
          failureThreshold: 30
          # 就绪探针
        readinessProbe:
          exec:
            command: ["mysql", "-h", "127.0.0.1", "-e", "SELECT 1", "-p数据库密码"]
          initialDelaySeconds: 55
          periodSeconds: 10
          timeoutSeconds: 3
          failureThreshold: 30
      # 业务容器2(xtrabackup),用于后期同步master 的binglog并恢复数据
      - name: xtrabackup
        image: 镜像库地址/ist0ne/xtrabackup:1.0 
        ports:
        - name: xtrabackup
          containerPort: 3307
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: 数据库密码
        command:
        - bash
        - "-c"
        - |
          set -ex
          cd /var/lib/mysql
          # 从备份信息文件里读取MASTER_LOG_FILE和MASTER_LOG_POS这2个字段的值，用来拼装集群初始化SQL
          if [[ -f xtrabackup_slave_info ]]; then
            # 如果xtrabackup_slave_info文件存在，说明这个备份数据来自于另一个Slave节点
            # 这种情况下，XtraBackup工具在备份的时候，就已经在这个文件里自动生成了“CHANGE MASTER TO”SQL语句
            # 所以，只需要把这个文件重命名为change_master_to.sql.in，后面直接使用即可
            mv xtrabackup_slave_info change_master_to.sql.in
            # 所以，也就用不着xtrabackup_binlog_info了
            rm -f xtrabackup_binlog_info
          elif [[ -f xtrabackup_binlog_info ]]; then
            # 如果只是存在xtrabackup_binlog_info文件，说明备份来自于Master节点，就需要解析这个备份信息文件，读取所需的两个字段的值
            [[ $(cat xtrabackup_binlog_info) =~ ^(.*?)[[:space:]]+(.*?)$ ]] || exit 1
            rm xtrabackup_binlog_info
            # 把两个字段的值拼装成SQL，写入change_master_to.sql.in文件
            echo "CHANGE MASTER TO MASTER_LOG_FILE='${BASH_REMATCH[1]}',\
                  MASTER_LOG_POS=${BASH_REMATCH[2]}" > change_master_to.sql.in
          fi
          # 如果存在change_master_to.sql.in，就意味着需要做集群初始化工作
          if [[ -f change_master_to.sql.in ]]; then
            # 但一定要先等MySQL容器启动之后才能进行下一步连接MySQL的操作
            echo "Waiting for mysqld to be ready（accepting connections）"
            until mysql -h 127.0.0.1 -uroot -p${MYSQL_ROOT_PASSWORD} -e "SELECT 1"; do sleep 1; done
            echo "Initializing replication from clone position"
            # 将文件change_master_to.sql.in改个名字
            # 防止这个Container重启的时候，因为又找到了change_master_to.sql.in，从而重复执行一遍初始化流程
            mv change_master_to.sql.in change_master_to.sql.orig
            # 使用change_master_to.sql.orig的内容，也就是前面拼装的SQL，组成一个完整的初始化和启动Slave的SQL语句
            mysql -h 127.0.0.1 -uroot -p${MYSQL_ROOT_PASSWORD} << EOF
          $(< change_master_to.sql.orig),
            MASTER_HOST='mysql-0.mysql',
            MASTER_USER='root',
            MASTER_PASSWORD='${MYSQL_ROOT_PASSWORD}',
            MASTER_CONNECT_RETRY=10;
                  START SLAVE;
          
          EOF
          fi
          # 使用 ncat 监听 3307 端口。
          # 它的作用是，在收到传输请求的时候，直接执行 xtrabackup --backup 命令，备份 MySQL 的数据并发送给请求者
          exec ncat --listen --keep-open --send-only --max-conns=1 3307 -c \
            "xtrabackup --backup --slave-info --stream=xbstream --host=127.0.0.1 --user=root --password=${MYSQL_ROOT_PASSWORD}"
        volumeMounts:
        - name: data
          mountPath: /var/lib/mysql
          subPath: mysql
        - name: conf
          mountPath: /etc/mysql/conf.d
      volumes:
      - name: conf
        emptyDir: {}
      - name: config-map
        configMap:
          name: mysql       
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes:
      - "ReadWriteOnce"
      storageClassName: mysql-master-slave-two
      resources:
        requests:
          storage: 9Gi
```

### Service

```
# （Headless Service） 
apiVersion: v1
kind: Service
metadata:
  namespace: mysql-master-slave
  name: mysql
  labels:
    app: mysql
    app.kubernetes.io/name: mysql
spec:
  ports:
  - name: mysql
    port: 3306
  clusterIP: None
  selector:
    app: mysql
---
# read only-master and  slave
apiVersion: v1
kind: Service
metadata:
  name: mysql-read
  namespace: mysql-master-slave
  labels:
    app: mysql
    app.kubernetes.io/name: mysql
    readonly: "true"
spec:
  type: NodePort
  ports:
  - name: mysql
    nodePort: 13306
    port: 3306
    protocol: TCP
    targetPort: 3306
  selector:
    app: mysql
    
--- 
# Reading and writing：only master
apiVersion: v1
kind: Service
metadata:
  name: mysql-readwrite
  namespace: kerry
  labels:
    app: mysql
spec:
  ports:
  - name: mysql
    port: 3306
    targetPort: 3306
    nodePort: 23306
  selector:
  # master pod name
    statefulset.kubernetes.io/pod-name: mysql-0
  type: NodePort
```

## 使用

ip(k8s Any node),eg：10.0.0.1

10.0.0.1:23306（wr：master db）

10.0.0.1:13306（read only:master db、slave db ）



## 测试

```
# 登录
mysqladmin ping -uroot -p'your db password'
mysql -uroot -p'your db password';


# Status query:slave、master
show slave status \G
show master status \G

# create db
create db database wcltest1;
show databases;

# Manual synchronization
CHANGE MASTER TO MASTER_HOST='mysql-0.mysql', 
MASTER_USER='root', 
MASTER_PASSWORD='your db password', 
MASTER_LOG_FILE='mysql-0-bin.xxx', 
MASTER_LOG_POS= xxx;

# 查看用户
select host,user,authentication_string from mysql.user;  

# 其他
update mysql.user set Host='%' where user='root';
update mysql.user set authentication_string=PASSWORD('your db password') where USER='root';

# 刷新配置
flush privileges；
```



## 单体

```
---
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations: {}
  labels:
    k8s.kuboard.cn/layer: db
    k8s.kuboard.cn/name: mysql
  name: mysql
  namespace: mysql-ms
spec:
  progressDeadlineSeconds: 600
  replicas: 1
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      k8s.kuboard.cn/layer: db
      k8s.kuboard.cn/name: mysql
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      creationTimestamp: null
      labels:
        k8s.kuboard.cn/layer: db
        k8s.kuboard.cn/name: mysql
    spec:
      affinity: {}
      containers:
        - args:
            - '--max-connections=1000'
          env:
            - name: MYSQL_ROOT_PASSWORD
              value: 数据库密码
            - name: TZ
              value: Asia/Shanghai
          image: '镜像库地址/mysql:5.7'
          imagePullPolicy: IfNotPresent
          name: mysql
          ports:
            - containerPort: 3306
              protocol: TCP
          resources: {}
          terminationMessagePath: /dev/termination-log
          terminationMessagePolicy: File
          volumeMounts:
            - mountPath: /var/lib/mysql
              name: mysql-data
            - mountPath: /etc/mysql/conf.d/my.conf
              name: mysql-conf
              subPath: my.conf
      dnsPolicy: ClusterFirst
      nodeName: localhost.localdomain
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30
      volumes:
        - name: mysql-data
          nfs:
            path: /home/nfs/data/wcl_mysql
            # Need to modify:your nfs ip
            server: 127.0.0.1
        - name: mysql-conf
          nfs:
           # Need to modify:your nfs ip
            path: /home/nfs/config/wcl-mysql
            server: 127.0.0.1
```