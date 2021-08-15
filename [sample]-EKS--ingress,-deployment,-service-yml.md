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
    ccs-cm-ingress   <none>   ccs.cm.sktelecom.com   k8s-ccssandb-ccscming-be956483a9-850908086.ap-northeast-2.elb.amazonaws.com   80      14m
    [ec2-user@ip-192-168-19-6 k8s]$ nslookup k8s-ccssandb-ccscming-be956483a9-850908086.ap-northeast-2.elb.amazonaws.com
    Server:     192.168.19.2
    Address:    192.168.19.2#53
 
    Non-authoritative answer:
    Name:   k8s-ccssandb-ccscming-be956483a9-850908086.ap-northeast-2.elb.amazonaws.com
    Address: 3.36.37.191
    Name:   k8s-ccssandb-ccscming-be956483a9-850908086.ap-northeast-2.elb.amazonaws.com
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
            image: 580008524617.dkr.ecr.ap-northeast-2.amazonaws.com/ccs
            ports:
            - containerPort: 8080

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
