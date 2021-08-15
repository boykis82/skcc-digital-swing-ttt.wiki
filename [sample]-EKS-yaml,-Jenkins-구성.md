# 1. EKS 구성
## 1) Ingress 구성 
### Ingress.yml

    apiVersion: extensions/v1beta1
    kind: Ingress
    metadata:
      annotations:
        alb.ingress.kubernetes.io/target-type: instance #alb의 타겟 그룹이 service로 연결됨
        alb.ingress.kubernetes.io/scheme: internet-facing #public ip 할당
        kubernetes.io/ingress.class: alb  #alb-controller 사용 설정
      name: ccs-cm-ingress
     spec:
     rules:
      - host: ccs.cm.sktelecom.com
        http:
          paths:
          - backend:
              serviceName: ccs-cm
              servicePort: 8080
            path: /*
 


### alb - ingress 확인 및 IP확인
    ec2-user@ip-192-168-19-6 k8s]$ kubectl get ingress -n ccs-sandbox
    Warning: extensions/v1beta1 Ingress is deprecated in v1.14+, unavailable in v1.22+; use networking.k8s.io/v1 Ingress
    NAME             CLASS    HOSTS                  ADDRESS                                                                        
    PORTS   AGE
    ccs-cm-ingress   <none>   miniswing.skcc.com   k8s-ccssandb-ccscming-xxxxxx.ap-northeast-2.elb.amazonaws.com   80      14m
    [ec2-user@ip-192-168-19-6 k8s]$ nslookup k8s-ccssandb-ccscming-xxxxxx.ap-northeast-2.elb.amazonaws.com
    Server:     192.168.19.2
    Address:    192.168.19.2#53
 
    Non-authoritative answer:
    Name:   k8s-ccssandb-ccscming-xxxxxx.ap-northeast-2.elb.amazonaws.com
    Address: 3.36.37.191
    Name:   k8s-ccssandb-ccscming-xxxxxx.ap-northeast-2.elb.amazonaws.com
    Address: 13.124.6.58
### PC hosts ip 설정
    3.36.37.191 miniswing.skcc.com

## 2) k8s Service 구성
### k8s-service.yml
    apiVersion: v1
    kind: Service
    metadata:
        name: ccs-cm
        namespace: ccs-sandbox
        labels:
            app: ccs-cm
    spec:
        selector:
            app: ccs-cm
        type: LoadBalancer
        ports:
        - protocol: TCP
        port: 8080
        targetPort: 8080

## 3) deployment  구성
### deployment.yml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: ccs-cm-deployemt
      namespace: ccs-sandbox
      labels:
        app: ccs-cm
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: ccs-cm
      template:
        metadata:
          labels:
            app: ccs-cm
        spec:
          affinity:
            nodeAffinity:
              requiredDuringSchedulingIgnoredDuringExecution:
                nodeSelectorTerms:
                - matchExpressions:
                  - key: beta.kubernetes.io/arch
                    operator: In
                    values:
                    - amd64
                    - arm64
          containers:
          - name: ccs-cm
            image: 58xxxxxxxx.dkr.ecr.ap-northeast-2.amazonaws.com/ccs
            ports:
            - containerPort: 8080
## Dockerfile 
    ARG DOCKER_REGISTRY
    FROM ${DOCKER_REGISTRY}/infra/openjdk8-utf8:1.0.1
    
    ARG VERSION
    ARG BUILD_ENV
    
    ADD ./target/app.jar /app.jar
    
    USER    appadmin
    WORKDIR /home/appadmin
    
    ENTRYPOINT java -Xms1536m -Xmx1536m -XX:NewSize=768m -XX:MaxNewSize=768m -XX:MaxMetaspaceSize=256m -XX:MetaspaceSize=256m -XX:ParallelGCThreads=2 \
                    -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+PrintHeapAtGC -Xloggc:/gclog/gc_${HOSTNAME}_$(date +%Y%m%d%H%M%S).log -Dgclog_file=/gclog/gc_${HOSTNAME}_$(date +%Y%m%d%H%M%S).log \
                    -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/gclog/${HOSTNAME}.log \

## pvc 생성
### EFS 로 storageclass생성
* CSI efs driver pod 생성
* storageclasse 생성
### storageclass로 pvc 생성
    kind: PersistentVolumeClaim
    apiVersion: v1
    metadata:
      name: ccs-pvc-cmlog
      namespace: ccs-sandbox
      annotations:
        volume.beta.kubernetes.io/storage-class: "ccs-dev-an2-eks-sc-efs-pvc"
    spec:
    accessModes:
        - ReadWriteMany
    resources:
        requests:
        storage: 100Mi
### K8s PVC 생성 확인
    [ec2-user@ip-192-168-19-6 k8s]$ kubectl get pvc -n ccs-sandbox
    NAME                 STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS                        AGE
    ccs-pvc-cmlog        Bound    pvc-aa34d7d8-ab36-4858-80b8-a8b82ded1340   100Mi      RWX            ccs-dev-an2-eks-sc-efs-pvc          111s
### deployment 설정 예제
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: ccs-cm-deployemt
      namespace: ccs-sandbox
      labels:
        app: ccs-cm
    spec:
      replicas: 1
      selector:
        matchLabels:
          app: ccs-cm
      template:
        metadata:
          labels:
            app: ccs-cm
        spec:
        containers:
            ...
            resources:
              requests:
                cpu: "200m"
                memory: "1792Mi"
              limits:
                cpu: "1000m"
                memory: "3790Mi"
            volumeMounts:
            - mountPath: "/cmlog"
            name: ccs-cmlog
        volumes:
        - name: ccs-cmlog
          persistentVolumeClaim:
            claimName: ccs-pvc-cmlog
                   
## 4) K8s에 AWS secret 생성
    #시크릿 생성 [-n 네임스페이스 지정 ], [aws-credentials : 시크릿명], [시크릿 키값 : aws_access_key_id, aws_secret_access_key ]
    kubectl create secret generic aws-credentials -n ccs-sandbox --from-literal=aws_access_key_id=aws_access_key_id_value --from-literal=aws_secret_access_key=aws_secret_access_key_value
 
    #시크릿 조회
    [ec2-user@ip-192-168-19-6 k8s]$ kubectl get secrets -n ccs-sandbox aws-credentials
    NAME              TYPE     DATA   AGE
    aws-credentials   Opaque   2      41m
 
    #시크릿 수정
    kubectl edit secrets -n ccs-sandbox aws-credentials
 
    #시크릿 삭제
    kubectl delete secrets -n ccs-sandbox aws-credentials
 
    #전체 시크릿 목록 조회
    kubectl get secrets -A

# 2. Jenkins 구성
## Jenkins Master -> Jenkins Slave(EC2 Bastion) SSH 접속 설정
### Jenkins Master SSH키 생성
    #SSH 키 생성
    ubuntu@ip-172-31-11-163:~$ ssh-keygen
    
    ubuntu@ip-172-31-11-163:~$ cd ~/.ssh
    ubuntu@ip-172-31-11-163:~/.ssh$ ls
    authorized_keys  id_rsa  id_rsa.pub  known_hosts
### Jenkins Slave (EC2 Bastion)에 Masger의 공개키 등록
    [ec2-user@ip-192-168-19-6 k8s]$ cd ~/.ssh
    [ec2-user@ip-192-168-19-6 .ssh]$ ls
    authorized_keys  ccs-dev-an2-db.key  known_hosts
    
    # Slave 의 authorized_keys에 Master의 공개키 복사 저장
    [ec2-user@ip-192-168-19-6 .ssh]$ vi authorized_keys
### Jenkins Master 에 Jenkins 기본 설치 및 계정 생성
    #1) java 1.8 설치
    ubuntu@ip-172-31-11-163:~$sudo apt install openjdk-8-jdk
    
    ubuntu@ip-172-31-11-163:~$ java -version
    openjdk version "1.8.0_292"
    OpenJDK Runtime Environment (build 1.8.0_292-8u292-b10-0ubuntu1~18.04-b10)
    OpenJDK 64-Bit Server VM (build 25.292-b10, mixed mode)
    
    #2) Git 설치
    ubuntu@ip-172-31-11-163:~$sudo apt-get install git
    
    ubuntu@ip-172-31-11-163:~/.ssh$ git version
    git version 2.17.1
    
    #3) Jenkins 설치
    #3-1) Jenkins 설치를 위해 Repository key 추가
    ubuntu@ip-172-31-11-163:~$wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
    
    #3-2) 서버의 sources.list에 Jenkins 패키지 저장소를 추가
    ubuntu@ip-172-31-11-163:~$sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > \
        /etc/apt/sources.list.d/jenkins.list'
    
    #3-3) 패키지 인덱스 정보 업데이트
    ubuntu@ip-172-31-11-163:~$sudo apt-get update
    
    #3-4) Jenkins 패키지 설치
    ubuntu@ip-172-31-11-163:~$sudo apt-get install jenkins
    
    #3-5) Jenkins port 변경
    ubuntu@ip-172-31-11-163:~$ sudo vi /etc/default/jenkins
    
    HTTP_PORT=8888
    
    #4) Jenkins 실행하기
    ubuntu@ip-172-31-11-163:~$sudo systemctl start jenkins
    
    #4-1) jenkins service의 상태 체크
    ubuntu@ip-172-31-11-163:~$sudo systemctl status jenkins
### aws Jenkins Master 방화벽(security group) 설정
###  Jenkins slave 노드 생성
#### jenkins master console 로그인
#### 노드 생성
* Dashboard > Nodes > 생성 > "설정"  메뉴 선택 후 항목 입력
* Name
* Number of executors : 1
* Remote root directory : slave ec2의 구동 home dir
* Labels : 
* Launch method : SSH
        : Host
        : Credentials


## Pipeline에서 사용할 Git 배포용 계정 정보

* IMAGE_REPO_DOMAIN	58xxxxxxxx.dkr.ecr.ap-northeast-2.amazonaws.com/ccs	도커 이미지 레퍼지토리 URL	Docker 이미지 푸시 할 ECR 도메인
* GIT_REPOSITORY_URL	https://github.com/boykis82/skcc-digital-swing-ttt.git	소스코드 레퍼지토리 URL	소스코드 체크아웃 할 Git URL
* AWS_REGION	ap-northeast-2	AWS 리전(서울)	AWS 리전
* GIT_CREDENTIALS_ID	boykis82/**	Bitbucket 로그인 계정정보	Git 체크아웃하기 위한 DevOps 계정정보

## Jenkins Pipeline 구성
### Pipeline script
    pipeline {
        // JOB node
        agent {
            // Jenkins slave node 지정
            node 'CCS-DEV-AN2-EC2-BASTION'
        }
        
        // Maven 사용
        tools {
            // Install the Maven version configured as "M3" and add it to the path.
            maven 'Maven 3.6.3'
        }
        
        //
        environment {
            // Credentials
            GIT_REPOSITORY_URL = credentials('GIT_REPOSITORY_URL')
            // Credentials
            GIT_CREDENTIALS_ID = 'GIT_CREDENTIALS_ID'
            // build git branch
            GIT_BRANCH = '*/dev'
            // Credentials
            AWS_REGION = credentials('AWS_REGION')
            // Credentials
            IMAGE_REPO_DOMAIN = credentials('IMAGE_REPO_DOMAIN')
            // App name
            APP_NAME = 'manager'
            IMAGE_NAME = "ccs-$APP_NAME"
            // deploy (dev, stg)
            DEPLOY_ENV = 'dev'
            // docker image tag
            IMAGE_TAG = 'dev'
            // Source App path
            APP_SRC_PATH = "."
        }
        stages {
            stage('Checkout source') {
                steps {
                    checkout scm: [$class: 'GitSCM', userRemoteConfigs: [[url: GIT_REPOSITORY_URL, credentialsId: GIT_CREDENTIALS_ID ]], branches: [[name: GIT_BRANCH]]], poll: false
                    //git branch: 'dev', url: GIT_REPOSITORY_URL, credentialsId: GIT_CREDENTIALS_ID
                }
            }
            
            // Secret 정보 replace
            stage('Secret Manager') {
                steps {
                    // App path
                    dir("$APP_SRC_PATH") {
                        sh 'pwd'
                        sh 'echo $DEPLOY_ENV'
                        // NODE Parameter : deploy (dev, stg)
                        sh 'chmod 777 ccs_replacer'
                        sh './ccs_replacer -f secretConfig.yml -e $DEPLOY_ENV'
                        sh './ccs_replacer -f secretConfig-pom.yml -e $DEPLOY_ENV'
                        sh './ccs_replacer -f secretConfig-app.yml -e $DEPLOY_ENV'
                    }
                }
            }
            
            stage('Docker image build') {
                steps {
                    // App path
                    dir("$APP_SRC_PATH") {
                        sh 'echo $DEPLOY_ENV'
                        // NODE Parameter : deploy (dev, stg)
                        //
                        sh 'mvn clean install -DskipTests'
                        sh 'mvn package -P$DEPLOY_ENV -DskipTests verify jib:dockerBuild'
                        //sh 'mvn package -P$DEPLOY_ENV,swagger -DskipTests verify jib:dockerBuild'
                        //sh 'docker build --build-arg NODE=$DEPLOY_ENV -t ccs:latest .'
                    }
                }
            }
            stage('Docker image push') {
                steps {
                    // AWS ECR login
                    sh 'aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $IMAGE_REPO_DOMAIN'
                    // image tagging
                    sh 'docker tag ccs $IMAGE_REPO_DOMAIN'
                    // push image
                    sh 'docker push $IMAGE_REPO_DOMAIN'
                }
            }
        
            stage('Deploy on EKS') {
                steps {
                    // App path
                    dir("$APP_SRC_PATH") {
                    // deploy k8s resource delete
                    script {
                        try {
                            sh 'kubectl delete -f k8s/ccs_cm-deployment-$DEPLOY_ENV.yml'
                        } catch (e) {
                            sh 'echo Fail to delete k8s resources!!'
                        }
                    }
                    // app resource deploy
                    sh 'kubectl apply -f k8s/ccs_cm-deployment-$DEPLOY_ENV.yml'
                    }
                }
            }
            
            
        }
    }

### jenkins pipeline dashboard 설정
"Advanced Project Options" > Pipeline > Definitiion script 내용 입력