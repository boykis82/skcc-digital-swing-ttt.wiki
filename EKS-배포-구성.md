EKS 환경의 배포관련 설정 정리

* Dockerfile
* Deployment.yml
* Service.yml
* Ingress.yml


docker image push/pull 예제

    $ aws ecr get-login-password --region ap-northeast-2 | docker login --username AWS --password-stdin 076554559743.dkr.ecr.ap-northeast-2.amazonaws.com
    $ docker build -t customer .
    $ docker tag customer:latest 076554559743.dkr.ecr.ap-northeast-2.amazonaws.com/customer:latest
    $ docker push 076554559743.dkr.ecr.ap-northeast-2.amazonaws.com/customer:latest



