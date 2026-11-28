## Redis
Redis는 주로 **세션 또는 캐시 데이터 저장소**로 사용한다. 단일 인스턴스나 Redis Cluster로 구성할 수 있다.

- [Redis 7.4 릴리스 노트](https://redis.io/docs/latest/operate/rc/changelog/version-release-notes/7-4/)
- [Redis 8.12 릴리스 노트](https://redis.io/docs/latest/develop/whats-new/8-12/)

#### 버전별 보안 지원 종료일(EOL)

2026-11-28 기준.

| 버전 | EOL |
| --- | --- |
| 8.12 | 미정 |
| 8.10 | 미정 |
| 8.8 | 2027-01-29 |
| 8.6 | 2026-11-25 |
| 8.4 | 2026-08-10 |
| 8.2 | 2030-09-01 |
| 8.0 | 2026-12-01 |
| 7.4 | 2029-12-01 |
| 7.2 | 2029-12-01 |
| 7.0 | 2024-07-29 |
| 6.2 | 2027-04-01 |
| 6.0 | 2022-05-31 |
| 5.0 | 2022-04-27 |

- [endoflife.date Redis 지원 일정](https://endoflife.date/redis)
- [Redis 버전 지원 정책](https://redis.io/docs/latest/operate/oss_and_stack/install/version-mgmt/)

#### 클라이언트

- [redis-cli](https://redis.io/docs/latest/develop/tools/cli/)
- [lettuce](https://redis.github.io/lettuce/)
- [go-redis](https://github.com/redis/go-redis)

```shell
$ redis-cli INFO server | grep '^redis_version:'
```

#### 글 또는 영상
- [ZooKeeper를 활용한 Redis Cluster 관리](https://d2.naver.com/helloworld/294797)
- [쿠버네티스에 레디스 캐시 클러스터 구축기](https://tech.kakao.com/2022/02/09/k8s-redis/)
- [Kubernetes와 Redis를 이용한 캐시 팜 구성](https://tech.kakao.com/2020/11/10/if-kakao-2020-commentary-01-kakao/)
- [NHN FORWARD, 레디스 야무지게 사용하기](https://www.youtube.com/watch?v=92NizoBL4uA)
- [우아한테크세미나, 우아한 레디스](https://www.youtube.com/watch?v=mPB2CZiAkKM)
- [개발자를 위한 레디스 튜토리얼 01](https://meetup.toast.com/posts/224)
- [ElastiCache for Redis 사용 시 지연 시간이 긴 문제를 해결하려면 어떻게 해야 합니까?](https://aws.amazon.com/ko/premiumsupport/knowledge-center/elasticache-redis-correct-high-latency/)


#### 대체제

- [Dragonfly - A Modern Redis Replacement](https://dragonflydb.io/)
- [KeyDB - A Multithreaded Fork of Redis](https://docs.keydb.dev/)