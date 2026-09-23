# Dockerのプロキシ設定を削除する手順

## 概要

プロキシのURLが接続できないDNSサーバー（または名前解決できないホスト）を指しているため、ローカル環境でDockerのDNSルックアップエラーが発生するケースの対処法です。

Dockerのプロキシ設定は複数の場所に書かれている可能性があります。まず設定箇所を特定し、該当箇所を削除します。

## 手順1: プロキシの設定箇所を確認する

```bash
# Dockerデーモン側のプロキシ（イメージのpullなどに使用）
docker info | grep -i proxy

# コンテナに渡されているプロキシ
docker run --rm busybox env | grep -i proxy

# シェルの環境変数
env | grep -i proxy
```

## 手順2: 設定箇所ごとに削除する

### 2-1. クライアント設定 `~/.docker/config.json`

`"proxies"` ブロックがあると、全コンテナとビルドに `HTTP_PROXY` などが自動で注入されます。

削除前の例:

```json
{
  "auths": { ... },
  "proxies": {
    "default": {
      "httpProxy": "http://proxy.example.com:8080",
      "httpsProxy": "http://proxy.example.com:8080",
      "noProxy": "localhost,127.0.0.1"
    }
  }
}
```

`"proxies"` ブロックを丸ごと削除します。ファイルの変更だけで反映され、Dockerの再起動は不要です。

### 2-2. デーモン設定 `/etc/docker/daemon.json`

`"proxies"` の項目があれば削除し、Dockerを再起動します。

```bash
sudo systemctl restart docker
```

### 2-3. systemd の設定

`/etc/systemd/system/docker.service.d/http-proxy.conf`（ファイル名は環境によって異なります）を削除し、設定を反映します。

```bash
sudo rm /etc/systemd/system/docker.service.d/http-proxy.conf
sudo systemctl daemon-reload
sudo systemctl restart docker
```

### 2-4. Docker Desktop（Windows / Mac）

Settings → Resources → Proxies を開き、**Manual proxy configuration** をオフにして **Apply & Restart** をクリックします。

### 2-5. シェルの環境変数

`~/.bashrc`、`~/.profile`、`~/.zshrc`、`/etc/environment` などにある以下のような行を削除します。

```bash
export HTTP_PROXY=http://proxy.example.com:8080
export HTTPS_PROXY=http://proxy.example.com:8080
```

現在のシェルでは次のコマンドで解除できます。

```bash
unset HTTP_PROXY HTTPS_PROXY NO_PROXY http_proxy https_proxy no_proxy
```

## 手順3: プロジェクト側の設定を確認する

| 場所 | 確認・削除する内容 |
|---|---|
| Dockerfile | `ENV HTTP_PROXY=...` や `ARG HTTP_PROXY` |
| docker-compose.yml | `environment:` や `build.args:` のプロキシ指定 |
| `.env` ファイル | `HTTP_PROXY` などの定義 |
| apt設定 | `/etc/apt/apt.conf.d/` 配下のプロキシ設定をコピーしている箇所 |

## 手順4: 反映して確認する

イメージに焼き込まれたプロキシ設定はビルドキャッシュに残るため、キャッシュなしで再ビルドします。

```bash
docker compose build --no-cache
```

プロキシが渡されていないことを確認します（何も表示されなければOK）。

```bash
docker run --rm busybox env | grep -i proxy
docker info | grep -i proxy
```

## 補足: 社内環境とローカル環境を切り替えたい場合

プロキシ設定を完全に削除せず、環境に応じて切り替える方法もあります。

- **NO_PROXY を活用する**: `~/.docker/config.json` の `noProxy` にプロキシを経由させたくないホストを追加します。
- **設定ファイルを切り替える**: `DOCKER_CONFIG` 環境変数で、プロキシあり・なしの設定ディレクトリを使い分けます。

  ```bash
  # プロキシなしの設定を使う場合
  export DOCKER_CONFIG=~/.docker-local
  ```

- **compose の .env で管理する**: プロキシ値を `.env` に記述し、環境ごとにファイルを切り替えます。
