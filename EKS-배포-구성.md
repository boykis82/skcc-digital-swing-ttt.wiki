EKS 환경의 배포관련 설정 정리

* Dockerfile
* Deployment.yml
* Service.yml
* Ingress.yml


docker image push/pull 예제

$ docker build -t 734584164798.dkr.ecr.ap-northeast-2.amazonaws.com/aws-batch/get-users-from-db:1.0.0 .
$ docker push 734584164798.dkr.ecr.ap-northeast-2.amazonaws.com/aws-batch/get-users-from-db:1.0.0

$ aws ecr get-login-password --region ap-northeast-2 | docker login --username AWS --password-stdin 734584164798.dkr.ecr.ap-northeast-2.amazonaws.com

# AWS ECR에서 Repository 생성 하고, 주소 가져와서 아래의 명령어 수행
$ aws ecr get-login-password --region ap-northeast-2 | docker login --username AWS --password-stdin 734584164798.dkr.ecr.ap-northeast-2.amazonaws.com
Login Succeeded

# getUsersFromDb 디렉토리에서
$ docker build -t 734584164798.dkr.ecr.ap-northeast-2.amazonaws.com/aws-batch/get-users-from-db:1.0.0 .
$ docker push 734584164798.dkr.ecr.ap-northeast-2.amazonaws.com/aws-batch/get-users-from-db:1.0.0



