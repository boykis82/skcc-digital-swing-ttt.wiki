EKS 환경의 배포관련 설정 정리

* Dockerfile
* Deployment.yml
* Service.yml
* Ingress.yml

## Frontend 서비스 yaml
ingress, frontend service, frontend deployment

ingress 는 frontend 서비스와  alb 연동해 줌

frontend.yaml

    ##::::::::::::::
    ##front-ingress
    ##::::::::::::::
    ---
    apiVersion: networking.k8s.io/v1beta1
    kind: Ingress
    metadata:
      namespace: customer-ns
      name: front-ingress
      annotations:
        kubernetes.io/ingress.class: alb
        alb.ingress.kubernetes.io/scheme: internet-facing
        alb.ingress.kubernetes.io/target-type: ip
    spec:
      rules:
        - http:
            paths:
              - path: /*
                backend:
                  serviceName: frontend
                  servicePort: 80

    ##::::::::::::::
    ##frontend-deplyment
    ##::::::::::::::
    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: frontend
      namespace: customer-ns
    spec:
      replicas: 1
      selector:
        matchLabels:
        app.kubernetes.io/name: frontend
      template:
        metadata:
          labels:
            app.kubernetes.io/name: frontend
        spec:
          containers:
          - name: frontend
            image: 07655xxxxxx.dkr.ecr.ap-northeast-2.amazonaws.com/frontend:latest
            ports:
            - containerPort: 8080
            volumeMounts:
            - name: cust-log
              mountPath: /var/log
          volumes:
          - name: cust-log
            persistentVolumeClaim:
              claimName: efs-storage-claim

    ##::::::::::::::
    ##frontend-svc
    ##::::::::::::::
    ---
    apiVersion: v1
    kind: Service
    metadata:
      namespace: customer-ns
      name: frontend
      labels:
        app.kubernetes.io/name: frontend
    spec:
      ports:
        - port: 80
          targetPort: 8080
          protocol: TCP
      type: NodePort
      selector:
        app.kubernetes.io/name: frontend


ingress, service, deployment 배포 

    [ec2-user@ip-10-0-0-226 k8s]$ kubectl apply -f frontend.yaml
    ingress.extensions/front-ingress created
    dervice/frontend created
    d​deployment.apps/frontend created

    [ec2-user@ip-10-0-0-226 k8s]$ kubectl get ingress,svc,deploy -n customer-ns
    NAME                               CLASS    HOSTS   ADDRESS                                                                        PORTS   AGE
    ingress.extensions/front-ingress   <none>   *       k8s-customer-fronting-xxxxxbcd65-xxxxx1421.ap-northeast-2.elb.amazonaws.com    80      15h

    NAME                      TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
    service/frontend          NodePort   172.20.162.243   <none>        80:30052/TCP   15h

    NAME                                  READY   UP-TO-DATE   AVAILABLE   AGE
    deployment.apps/frontend              1/1     1            1           15h

## legacy Customer 서비스 배포
customer는  backend 로  ingress 연동 없음

    ---
    ##::::::::::::::
    ##legacy-customer service
    ##::::::::::::::
    apiVersion: v1
    kind: Service
    metadata:
      namespace: customer-ns
      name: legacy-customer
      labels:
        app.kubernetes.io/name: customer
    spec:
      ports:
        - port: 80
          targetPort: 8080
          protocol: TCP
      type: NodePort
      selector:
        app.kubernetes.io/name: customer
    ---
    ##::::::::::::::
    ##customer-deplyment
    ##::::::::::::::
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: customer-deployment
      namespace: customer-ns
    spec:
      replicas: 1
      selector:
        matchLabels:
        app.kubernetes.io/name: customer
      template:
        metadata:
          labels:
            app.kubernetes.io/name: customer
        spec:
          containers:
          - name: customer
            image: 07655xxxxxxx.dkr.ecr.ap-northeast-2.amazonaws.com/customer:latest
            ports:
            - containerPort: 8080
            volumeMounts:
            - name: cust-log
              mountPath: /var/log
          volumes:
          - name: cust-log
            persistentVolumeClaim:
              claimName: efs-storage-claim

customer(backend) service, deployment 배포 

    [ec2-user@ip-10-0-0-226 k8s]$ kubectl apply -f customer.yaml
    dervice/legacy-customer created
    deployment.apps/customer created

    [ec2-user@ip-10-0-0-226 k8s]$ kubectl get svc,deploy -n customer-ns
    NAME                      TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
    service/frontend          NodePort   172.20.162.243   <none>        80:30052/TCP   15h
    service/legacy-customer   NodePort   172.20.244.12    <none>        80:32401/TCP   15h

    NAME                                  READY   UP-TO-DATE   AVAILABLE   AGE
    deployment.apps/customer              1/1     1            1           16h
    deployment.apps/frontend              1/1     1            1           15h

## New Customer 서비스 배포
frontend 가 없어 customer 와 ingress 연결 필요



# docker image push/pull 예제

    $ aws ecr get-login-password --region ap-northeast-2 | docker login --username AWS --password-stdin 07655xxxxxxxx.dkr.ecr.ap-northeast-2.amazonaws.com
    $ docker build -t customer .
    $ docker tag customer:latest 07655xxxxxx.dkr.ecr.ap-northeast-2.amazonaws.com/customer:latest
    $ docker push 07655xxxxxx.dkr.ecr.ap-northeast-2.amazonaws.com/customer:latest



