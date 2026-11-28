## Redis
여러가지 목적으로 사용할 수 있는 인 메모리 데이터 저장소.

- 기본 이미지 `redis:8.12-alpine`
- Redis 7.4는 실행 전에 `$env:REDIS_TAG = '7.4-alpine'` 설정
- 예제 비밀번호 `redispass`
- 버전 변경 전 `redis_data` 볼륨 백업. [Redis 업그레이드 가이드](https://redis.io/docs/latest/operate/oss_and_stack/install/upgrade/standalone/)

```powershell
docker compose up -d
docker compose exec redis redis-cli --askpass INFO server | Select-String '^redis_version:'
```
