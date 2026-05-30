# bitmagnet-setup

DHT 磁力搜索引擎，基于 [bitmagnet](https://github.com/bitmagnet-io/bitmagnet)。

## 启动

```bash
docker compose up -d
```

## 访问

- WebUI: http://127.0.0.1:3333/webui/
- GraphQL: http://127.0.0.1:3333/graphql

## 搜索磁力

```bash
docker exec bitmagnet-postgres psql -U postgres -d bitmagnet -c "SELECT name, info_hash, size FROM torrents WHERE name ILIKE '%关键词%' ORDER BY size DESC LIMIT 10;"
```
