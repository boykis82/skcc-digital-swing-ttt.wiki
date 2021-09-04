EKS 환경의 배포관련 설정 정리

* Dockerfile
* Deployment.yml
* Service.yml
* Ingress.yml

## Frontend 서비스 yaml
ingress, frontend service, frontend deployment

ingress 는 frontend 서비스와  alb 연동해 줌


    ##::::::::::::::
    ##front-ingress.yaml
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
    ##frontend-deplyment.yaml
    ##::::::::::::::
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
            image: 076554559743.dkr.ecr.ap-northeast-2.amazonaws.com/frontend:latest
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
    ##frontend-svc.yaml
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

    kubectl ingress 정보 조회
    [ec2-user@ip-10-0-0-226 k8s]$  kubectl get ingress -n customer-ns
    NAME            CLASS    HOSTS   ADDRESS                                                                        PORTS   AGE
    front-ingress   <none>   *       k8s-customer-fronting-bce14bcd65-248231421.ap-northeast-2.elb.amazonaws.com    80      15h

docker image push/pull 예제

    $ aws ecr get-login-password --region ap-northeast-2 | docker login --username AWS --password-stdin 076554559743.dkr.ecr.ap-northeast-2.amazonaws.com
    $ docker build -t customer .
    $ docker tag customer:latest 076554559743.dkr.ecr.ap-northeast-2.amazonaws.com/customer:latest
    $ docker push 076554559743.dkr.ecr.ap-northeast-2.amazonaws.com/customer:latest



