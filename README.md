```
# 启动 PostgreSQL（Homebrew 服务）
brew services restart postgresql@18

# 创建应用角色组（仅用于分组，不登录）
psql -U x -d postgres -c "CREATE ROLE app_role;"

# 创建业务用户
psql -U x -d postgres -c "CREATE USER biz_pay WITH PASSWORD 'StrongPwd1!';"

# 将业务用户加入应用角色组
psql -U x -d postgres -c "GRANT app_role TO biz_pay;"

# 创建业务数据库并指定所有者
psql -U x -d postgres -c "CREATE DATABASE biz_pay OWNER biz_pay;"
psql -U x -d postgres -c "ALTER ROLE biz_pay NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT;"

# 写入 pg_hba.conf（管理通道 + 应用通道）
cat <<'EOF' > /opt/homebrew/var/postgresql@18/pg_hba.conf
# TYPE  DATABASE  USER       ADDRESS            METHOD
local   all       all                          scram-sha-256
host    all       x            127.0.0.1/32    scram-sha-256
host    all       x            100.64.0.0/10   scram-sha-256
host    all       +app_role    127.0.0.1/32    scram-sha-256
EOF

# 重载 PostgreSQL 配置使 pg_hba.conf 生效
psql -U x -d postgres -c "SELECT pg_reload_conf();"

# 获取业务用户的 SCRAM 哈希
psql -U x -d postgres -t -c "SELECT rolname, rolpassword FROM pg_authid WHERE rolname='biz_pay';"

# 将业务用户写入 pgbouncer 的 userlist.txt（按用户名去重）
USER=biz_pay
HASH='SCRAM-SHA-256$4096:xxxx:yyyy'
sed -i '' "/^\"$USER\" /d" /opt/homebrew/etc/userlist.txt
echo "\"$USER\" \"$HASH\"" >> /opt/homebrew/etc/userlist.txt

# 重启 pgbouncer 使 userlist.txt 生效
brew services restart pgbouncer

# 验证通过 pgbouncer 连接业务数据库
psql -h 127.0.0.1 -p 6432 -U biz_pay -d biz_pay -W
```
