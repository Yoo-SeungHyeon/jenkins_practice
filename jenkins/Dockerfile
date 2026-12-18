# 공식 튜토리얼(https://www.jenkins.io/doc/book/installing/docker/)의 Jenkins 이미지
# - docker CLI 설치: 파이프라인에서 docker 명령을 쓰기 위해 (실제 Docker 엔진은 dind 컨테이너)
# - docker-workflow 플러그인: Jenkinsfile의 agent { docker { ... } } 문법 제공
FROM jenkins/jenkins:lts-jdk21

USER root
RUN apt-get update && apt-get install -y lsb-release ca-certificates curl && \
    install -m 0755 -d /etc/apt/keyrings && \
    curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc && \
    chmod a+r /etc/apt/keyrings/docker.asc && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
    https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
    | tee /etc/apt/sources.list.d/docker.list > /dev/null && \
    apt-get update && apt-get install -y docker-ce-cli && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

USER jenkins
RUN jenkins-plugin-cli --plugins "blueocean docker-workflow json-path-api"
