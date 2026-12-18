# jenkins_practice


## Usage

```
docker compose -f jenkins/compose.yaml up -d --build   # 시작 (처음엔 이미지 빌드 포함)
docker compose -f jenkins/compose.yaml down            # 중지 (데이터는 볼륨에 남음)
docker compose -f jenkins/compose.yaml down -v         # 볼륨까지 삭제 = 완전 초기화
```
