#### Redis용 서버 설치 매뉴얼

- AlmaLinux 8·9
- Redis 7.4·8.12
- 아래 예제는 AlmaLinux 9 기준. AlmaLinux 8은 `rockylinux8` 사용.

#### Redis 저장소 등록

```shell
sudo tee /etc/yum.repos.d/redis.repo >/dev/null <<'EOF'
[Redis]
name=Redis
baseurl=https://packages.redis.io/rpm/rockylinux9
enabled=1
gpgcheck=1
gpgkey=https://packages.redis.io/gpg
EOF

sudo dnf --showduplicates --repo=Redis list redis
```

#### Redis 설치

```shell
# Redis 7.4
sudo dnf install 'redis-7.4.*'

# Redis 8.12
sudo dnf install 'redis-8.12.*'
```

패키지가 없으면 [Docker 예제](../../docker/redis-stack/README.md) 참고.

#### Redis 실행 및 버전 확인

```shell
sudo systemctl enable --now redis
redis-cli PING
redis-cli INFO server | grep '^redis_version:'
```

- [공식 RPM 설치 문서](https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/rpm/)
- [install-redis.sh](install-redis.sh) · AlmaLinux 8의 Redis 6 설치용
