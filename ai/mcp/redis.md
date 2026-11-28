## Redis MCP Server

- Redis 7.4·8.12 연결 예제
- `requirepass`로 인증하는 경우 `REDIS_USERNAME`은 `default`, `REDIS_PWD`는 Redis 비밀번호
- TLS 연결은 `REDIS_SSL=True` 설정

```json
{
  "mcpServers": {
    "redis": {
      "command": "uvx",
      "args": ["--from", "redis-mcp-server@latest", "redis-mcp-server"],
      "env": {
        "REDIS_HOST": "127.0.0.1",
        "REDIS_PORT": "6379",
        "REDIS_USERNAME": "default",
        "REDIS_PWD": "<Redis 비밀번호>"
      }
    }
  }
}
```

- [Redis MCP 공식 문서](https://redis.io/docs/latest/integrate/redis-mcp/install/)
- [이전 Redis MCP 서버](https://github.com/modelcontextprotocol/servers-archived/tree/main/src/redis)
