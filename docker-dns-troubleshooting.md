# Dockerコンテナ起動時のDNSルックアップエラー解決ガイド

## 概要

Dockerでコンテナを起動する際、接続できないDNSサーバーに問い合わせてしまい、名前解決（DNSルックアップ）に失敗するケースの原因と対処法をまとめます。

## 主な原因

Dockerは、ホストの `/etc/resolv.conf` を元にコンテナのDNS設定を生成します。

- **ローカルアドレスのDNS**: ホストのDNSが `127.0.0.53`（systemd-resolved）などのループバックアドレスの場合、コンテナからは利用できません。そのためDockerは `8.8.8.8` / `8.8.4.4` にフォールバックします。
- **外部DNSのブロック**: 社内ネットワークやプロキシ環境では、フォールバック先の `8.8.8.8` への通信が遮断されていることが多く、名前解決に失敗します。
- **VPNによる設定変更**: VPNの接続・切断でホストのDNSが変わったのに、Dockerが古い設定のまま動いている場合があります。

## 手順1: 現状を確認する

```bash
# コンテナが使っているDNS設定
docker run --rm busybox cat /etc/resolv.conf

# ホスト側のDNS設定
cat /etc/resolv.conf

# 実際の上流DNSサーバー（systemd-resolved環境）
resolvectl status
```

ホスト上で名前解決に成功するDNSサーバーのIPを確認しておきます。

```bash
nslookup example.com <DNSサーバーのIP>
```

## 手順2: コンテナ単位でDNSを指定する（即時対応）

### docker run の場合

```bash
docker run --dns 192.168.1.1 イメージ名
```

### docker-compose の場合

```yaml
services:
  app:
    image: イメージ名
    dns:
      - 192.168.1.1
```

## 手順3: Docker全体の既定DNSを変更する（恒久対応）

### Linux（Docker Engine）

`/etc/docker/daemon.json` を作成または編集します。

```json
{
  "dns": ["192.168.1.1", "8.8.8.8"]
}
```

設定後、Dockerを再起動します。

```bash
sudo systemctl restart docker
```

### Docker Desktop（Windows / Mac）

Settings → Docker Engine を開き、表示されるJSONに `"dns"` の設定を追記して **Apply & Restart** をクリックします。

> **注意**: 指定するIPは、手順1で確認した「ホストから実際に到達できるDNSサーバー」（社内DNS、ルーターなど）にしてください。

## 手順4: `docker build` 中にエラーが出る場合

ビルド時のDNSエラーは、ホストのネットワークを直接使うことで回避できる場合があります。

```bash
docker build --network=host .
```

docker-compose でビルドする場合:

```yaml
services:
  app:
    build:
      context: .
      network: host
```

## その他のチェックポイント

- **VPN利用時**: VPNの接続・切断後にエラーが発生する場合、Dockerを再起動するだけで解消することがあります。
- **WSL2環境**: `/etc/wsl.conf` に以下を設定し、`/etc/resolv.conf` を手動で正しいDNSに書き換える方法が有効です。

  ```ini
  [network]
  generateResolvConf = false
  ```

  設定後、PowerShellで `wsl --shutdown` を実行してWSLを再起動します。

- **プロキシ環境**: DNSだけでなく、HTTP/HTTPSプロキシの設定（`HTTP_PROXY` / `HTTPS_PROXY`）が必要な場合もあります。

## まとめ

| 対処法 | 適用範囲 | 用途 |
|---|---|---|
| `--dns` オプション | コンテナ単位 | 一時的な確認・特定コンテナのみ |
| compose の `dns:` | サービス単位 | プロジェクト単位での設定 |
| `daemon.json` | Docker全体 | 恒久的な対応 |
| `--network=host` | ビルド時 | ビルド中のDNSエラー回避 |

まずは手順1でホストが実際に使えるDNSサーバーを特定し、そのアドレスを手順2または手順3で指定するのが確実です。
