---
title: "Keycloak の Shared Signals Framework (SSF) 拡張をローカルでためしてみた"
emoji: "📡"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["keycloak", "openid", "ssf", "caep", "security"]
published: true
---

本投稿は、Keycloak に OpenID Shared Signals Framework (SSF) のサポートを追加する PoC 拡張 [identitytailor/keycloak-ssf-support](https://github.com/identitytailor/keycloak-ssf-support) をローカルで動かし、Keycloak を **Transmitter** として CAEP のイベントを PUSH / POLL で受け取るまでを試した際のメモです。

なお、当方の理解に基づいて記載していますが、認識が間違っている可能性は十分あります。もし、認識間違っている箇所があれば [GitHub](https://github.com/kg0r0) から Issue または PR を作成してご指摘いただけますと幸いです。

## Shared Signals Framework (SSF) とは

SSF は、OpenID Foundation の Shared Signals Working Group で策定されている、**サービス間でセキュリティに関するイベント (シグナル) を共有するためのフレームワーク**です。イベントを送信する側を **Transmitter**、受信する側を **Receiver** と呼び、両者の間に **Stream** を作成してイベントを配信します。

関連する仕様は概ね以下のような関係になっています。

| 仕様 | 概要 |
| --- | --- |
| [RFC 8417](https://www.rfc-editor.org/rfc/rfc8417) Security Event Token (SET) | イベントを表現する JWT のフォーマット |
| [RFC 8935](https://www.rfc-editor.org/rfc/rfc8935) Push-Based Delivery | Transmitter が Receiver に SET を HTTP POST する配信方式 |
| [RFC 8936](https://www.rfc-editor.org/rfc/rfc8936) Poll-Based Delivery | Receiver が Transmitter から SET を取得する配信方式 |
| [OpenID SSF](https://openid.net/specs/openid-sharedsignals-framework-1_0.html) | Transmitter のメタデータ、Stream 管理 API、Verification など |
| [OpenID CAEP](https://openid.net/specs/openid-caep-1_0.html) | セッション失効 (`session-revoked`) や認証情報変更 (`credential-change`) などのイベント定義 |
| [OpenID RISC](https://openid.net/specs/openid-risc-1_0.html) | アカウント乗っ取りや無効化などアカウントセキュリティ系のイベント定義 |

たとえば IdP でユーザーがログアウトしたことを `session-revoked` イベントとして連携先の SaaS に伝えることで、連携先も即座にセッションを破棄できる、といったユースケースが想定されています。

## 今回試す構成

[keycloak-ssf-support](https://github.com/identitytailor/keycloak-ssf-support) は Keycloak の拡張 (Provider) として実装されており、Transmitter と Receiver の両方の機能を持っています。

- **Transmitter**: Keycloak のイベント (ログアウト等) を CAEP イベントに変換し、Stream 経由で配信
- **Receiver**: 外部の Transmitter (例: [caep.dev](https://caep.dev/)) からイベントを受信し、Keycloak 上のセッションに反映

Receiver 側を試すには caep.dev のアクセストークンや外部から到達可能なエンドポイントが必要になるため、本投稿では **ローカルだけで完結する Transmitter 側** を試します。Receiver はホスト上で動かす数十行の Python スクリプトで代用します。

```mermaid
sequenceDiagram
    participant R as Receiver<br/>(ローカルの Python スクリプト)
    participant K as Keycloak (Transmitter)<br/>+ keycloak-ssf-support
    participant U as ユーザー (tester)

    R->>K: GET /ssf/.well-known/ssf-configuration
    R->>K: POST /ssf/streams (Stream 作成)
    R->>K: POST /ssf/verify
    K-->>R: PUSH: verification SET
    U->>K: ログアウト
    K-->>R: PUSH: session-revoked SET
```

検証環境は以下の通りです。

- macOS (Apple Silicon) / Docker Desktop
- Keycloak 26.4.0 (`quay.io/keycloak/keycloak:26.4.0`)
- keycloak-ssf-support `b3f05c5` (main) + 2 点の修正 (文末の「おまけ」を参照)

## 手順

### 1. ビルド

執筆時点の main のままでは Stream 作成などが動作しなかったため、修正を含むブランチを取得します (修正内容は文末の「おまけ」に記載しています)。

```sh
git clone https://github.com/kg0r0/keycloak-ssf-support.git
cd keycloak-ssf-support
git switch fix/transmitter-stream-creation-and-verification
```

ビルドには JDK 21 を利用します。手元の JDK 27 では Lombok (1.18.38) が動作せず、`cannot find symbol ... setEventsRequested` のようなエラーでビルドに失敗したため、ここでは Maven の公式イメージを利用してビルドしました。

```sh
docker run --rm -v "$PWD":/work -v ssf-m2:/root/.m2 -w /work \
  maven:3.9-eclipse-temurin-21 mvn -q clean verify -DskipTests
ls target/keycloak-ssf-support.jar
```

### 2. Keycloak の起動

`docker-compose.yml` には Keycloak / PostgreSQL / nginx が定義されています。nginx は `id.acme.test:1443` で TLS 終端するためのもので mkcert などで証明書を用意する必要がありますが、Transmitter を試すだけなら不要なので Keycloak と PostgreSQL のみ起動します。

```sh
docker compose up -d keycloak-db keycloak
```

起動時に `ssf-demo` Realm がインポートされ、以下のようにビルドした拡張が読み込まれていることが確認できます。

```
WARN  [org.keycloak.services] (build-7) KC-SERVICES0047: ssf (com.identitytailor.keycloak.ssf.SharedSignalsRealmResourceProvider$Factory) is implementing the internal SPI realm-restapi-extension. This SPI is internal and may change without notice
WARN  [org.keycloak.services] (build-7) KC-SERVICES0047: ssf-events (com.identitytailor.keycloak.ssf.transmitter.event.SsfEventListener$Factory) is implementing the internal SPI eventsListener. This SPI is internal and may change without notice
WARN  [org.keycloak.services] (build-7) KC-SERVICES0047: ssf-transmitter-key (com.identitytailor.keycloak.ssf.keys.TransmitterKeyProviderFactory) is implementing the internal SPI keys. This SPI is internal and may change without notice
...
INFO  [io.quarkus] (main) Keycloak 26.4.0 on JVM (powered by Quarkus 3.27.0) started in 5.267s. Listening on: http://0.0.0.0:8080
```

以降の手順で使う変数を定義しておきます。

```sh
export KC=http://localhost:18080/auth
export ISSUER=$KC/realms/ssf-demo
```

### 3. Transmitter のメタデータを確認

SSF の Transmitter は、Receiver が自身の設定を取得するためのメタデータを公開します。

```sh
curl -s $ISSUER/ssf/.well-known/ssf-configuration | jq
```

```json
{
  "spec_version": "1_0",
  "issuer": "http://localhost:18080/auth/realms/ssf-demo",
  "jwks_uri": "http://localhost:18080/auth/realms/ssf-demo/protocol/openid-connect/certs",
  "delivery_methods_supported": [
    "urn:ietf:rfc:8935"
  ],
  "configuration_endpoint": "http://localhost:18080/auth/realms/ssf-demo/ssf/streams",
  "status_endpoint": "http://localhost:18080/auth/realms/ssf-demo/ssf/streams/status",
  "verification_endpoint": "http://localhost:18080/auth/realms/ssf-demo/ssf/verify",
  "authorization_schemes": [
    {
      "spec_urn": "urn:ietf:rfc:6749"
    }
  ]
}
```

`delivery_methods_supported` には PUSH (`urn:ietf:rfc:8935`) のみが記載されていますが、後述の通り POLL (`urn:ietf:rfc:8936`) も実装されています。

:::message
SSF 仕様上、メタデータは `/.well-known/ssf-configuration/{issuer のパス}` で公開されます。リポジトリの nginx 設定 (`proxy/nginx.conf`) は、このパスを Keycloak の `/{realm のパス}/ssf/.well-known/ssf-configuration` に書き換えてプロキシする役割を担っています。
:::

### 4. SSF イベントリスナーの有効化

Keycloak のイベントを SSF のイベントに変換するのは `ssf-events` という Event Listener です。インポートされる `ssf-demo` Realm では有効になっていないため、管理コンソール (`http://localhost:18080/auth/admin`、`admin` / `admin`) から追加します。**これを忘れるとログアウトしても何も配信されません。**

- `ssf-demo` Realm を選択
- Realm settings > **Events** タブ > **Event listeners** で `ssf-events` を追加して **Save**

![Realm settings の Event listeners に ssf-events を追加](/images/d2faa21c51ea3c/realm-event-listeners.png)

現時点の実装では、Keycloak のイベントは以下のように CAEP イベントに変換されます。

| Keycloak のイベント | SSF (CAEP) のイベント |
| --- | --- |
| `LOGOUT` | `https://schemas.openid.net/secevent/caep/event-type/session-revoked` |
| `UPDATE_CREDENTIAL` | `https://schemas.openid.net/secevent/caep/event-type/credential-change` |

### 5. Receiver の起動

PUSH 配信を受け取る Receiver として、受信した SET をデコードして表示し `202 Accepted` を返すだけのスクリプトを用意します。**署名検証は行っていないため、動作確認用途に限ってください。**

```python:receiver.py
#!/usr/bin/env python3
"""Minimal SSF PUSH receiver (RFC 8935) for local testing.

Accepts POST /ssf/push with Content-Type: application/secevent+jwt,
prints the decoded SET header/payload and returns 202 Accepted.
Signature is NOT verified (demo only).
"""
import base64
import json
import sys
from datetime import datetime
from http.server import BaseHTTPRequestHandler, HTTPServer

PORT = int(sys.argv[1]) if len(sys.argv) > 1 else 8909


def b64url_decode(part: str) -> dict:
    part += "=" * (-len(part) % 4)
    return json.loads(base64.urlsafe_b64decode(part))


class Handler(BaseHTTPRequestHandler):
    def do_POST(self):
        body = self.rfile.read(int(self.headers.get("Content-Length", 0))).decode()
        print(f"\n=== {datetime.now().isoformat(timespec='seconds')} POST {self.path}", flush=True)
        print(f"Authorization: {self.headers.get('Authorization')}")
        print(f"Content-Type:  {self.headers.get('Content-Type')}")
        try:
            header, payload, _ = body.split(".")
            print("JWS header:", json.dumps(b64url_decode(header), indent=2))
            print("SET payload:", json.dumps(b64url_decode(payload), indent=2, ensure_ascii=False))
        except Exception as e:  # noqa: BLE001
            print("Could not decode SET:", e, body[:200])
        sys.stdout.flush()
        self.send_response(202)
        self.end_headers()

    def log_message(self, *args):
        pass


if __name__ == "__main__":
    print(f"SSF push receiver listening on :{PORT}", flush=True)
    HTTPServer(("0.0.0.0", PORT), Handler).serve_forever()
```

```sh
python3 receiver.py 8909
```

`docker-compose.yml` の `extra_hosts` で `receiver.example.com` がホスト (`host-gateway`) に向くように設定されているため、Keycloak コンテナからは `http://receiver.example.com:8909` でこのスクリプトに到達できます。

### 6. Receiver 用のアクセストークンを取得

Stream 管理 API などは Bearer トークンで保護されています。Receiver を表すクライアントを `ssf-demo` Realm に作成し、Client Credentials Grant でトークンを取得します。

- 管理コンソールの `ssf-demo` Realm で Clients > **Create client**
  - Client ID: `ssf-receiver`
  - Client authentication: **On**
  - Authentication flow: **Service accounts roles** のみチェック (Standard flow などは外す)
- 作成後、**Credentials** タブの Client Secret をコピー

```sh
export CLIENT_SECRET='<コピーした Client Secret>'

TOKEN=$(curl -s -X POST $ISSUER/protocol/openid-connect/token \
  -d grant_type=client_credentials -d client_id=ssf-receiver -d client_secret=$CLIENT_SECRET | jq -r .access_token)
```

:::message alert
現時点の実装では、Realm で有効なトークンであればどのクライアントでも全 Stream を参照・操作できます。この点はアップストリームの [identitytailor/keycloak-ssf-support#1](https://github.com/identitytailor/keycloak-ssf-support/pull/1) で audience による制限が提案されています。
:::

### 7. PUSH の Stream を作成

配信方式に PUSH (`urn:ietf:rfc:8935`) を指定して Stream を作成します。

```sh
curl -s -X POST $ISSUER/ssf/streams \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{
    "description": "demo push stream",
    "delivery": {
      "method": "urn:ietf:rfc:8935",
      "endpoint_url": "http://receiver.example.com:8909/ssf/push",
      "authorization_header": "dummyPushToken"
    },
    "events_requested": [
      "https://schemas.openid.net/secevent/caep/event-type/session-revoked",
      "https://schemas.openid.net/secevent/caep/event-type/credential-change"
    ]
  }' | tee push-stream.json | jq

SID=$(jq -r .stream_id push-stream.json)
```

```json
{
  "stream_id": "dc65346d-f2e6-4770-a257-11a30993b810",
  "iss": "http://localhost:18080/auth/realms/ssf-demo",
  "aud": [
    "ssf-receiver"
  ],
  "events_supported": [
    "https://schemas.openid.net/secevent/caep/event-type/session-revoked",
    "https://schemas.openid.net/secevent/caep/event-type/credential-change"
  ],
  "events_requested": [
    "https://schemas.openid.net/secevent/caep/event-type/session-revoked",
    "https://schemas.openid.net/secevent/caep/event-type/credential-change"
  ],
  "events_delivered": [
    "https://schemas.openid.net/secevent/caep/event-type/session-revoked",
    "https://schemas.openid.net/secevent/caep/event-type/credential-change"
  ],
  "delivery": {
    "method": "urn:ietf:rfc:8935",
    "endpoint_url": "http://receiver.example.com:8909/ssf/push",
    "authorization_header": "dummyPushToken"
  },
  "description": "demo push stream"
}
```

`aud` にはトークンを取得したクライアント (`ssf-receiver`) が、`events_delivered` には要求したイベントのうち Transmitter がサポートしているものが設定されています。

:::message
`authorization_header` の値は、配信時に `Authorization: Bearer <値>` として送信されます。`Bearer ` を含めて指定すると `Bearer Bearer ...` になってしまうので注意してください。
:::

:::message
現時点の実装では Stream はインメモリに保存されるため、Keycloak を再起動すると消えます。
:::

### 8. Verification

SSF には、Stream が正しく疎通しているかを確認するための [Verification](https://openid.net/specs/openid-sharedsignals-framework-1_0.html#section-8.1.4) の仕組みがあります。Receiver が `state` を指定して要求すると、Transmitter はその `state` を含む Verification イベントを配信します。

```sh
curl -s -X POST $ISSUER/ssf/verify \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d "{\"stream_id\":\"$SID\",\"state\":\"hello-ssf\"}"
```

Receiver 側に以下のように Verification イベントの SET が届きます。

```
=== 2026-12-12T02:21:11 POST /ssf/push
Authorization: Bearer dummyPushToken
Content-Type:  application/secevent+jwt
JWS header: {
  "alg": "RS256",
  "typ": "secevent+jwt",
  "kid": "siVCeLj2wdgrMJf_harU-rtKqRLzErCMIRs3YvOdVXg"
}
SET payload: {
  "jti": "9f07bce9-59c4-4d71-93e2-736e4db3bd05",
  "iss": "http://localhost:18080/auth/realms/ssf-demo",
  "iat": 1797009671,
  "aud": "ssf-receiver",
  "sub_id": {
    "format": "opaque",
    "id": "dc65346d-f2e6-4770-a257-11a30993b810"
  },
  "events": {
    "https://schemas.openid.net/secevent/ssf/event-type/verification": {
      "state": "hello-ssf"
    }
  },
  "txn": "1b66907a-2ccc-4a3c-a855-2ba4d4efc435"
}
```

`Content-Type` は `application/secevent+jwt`、JWS ヘッダの `typ` は `secevent+jwt` で、Realm の RSA 鍵で署名されています (`kid` は `jwks_uri` で公開されている鍵と一致します)。`sub_id` には `opaque` 形式で Stream ID が、`events` には要求時に指定した `state` が含まれています。

### 9. ログアウトで session-revoked を受け取る

いよいよ Keycloak のイベントを SSF イベントとして配信させます。ブラウザで Account Console (`http://localhost:18080/auth/realms/ssf-demo/account`) を開いて `tester` / `test` でログインし、画面右上のユーザー名 (`Theo Tester`) のメニューから **Sign out** します。

![Account Console の Sign out メニュー](/images/d2faa21c51ea3c/account-console-sign-out.png)

Receiver に CAEP の `session-revoked` イベントが届きます。

```
=== 2026-12-12T02:22:55 POST /ssf/push
Authorization: Bearer dummyPushToken
Content-Type:  application/secevent+jwt
JWS header: {
  "alg": "RS256",
  "typ": "secevent+jwt",
  "kid": "siVCeLj2wdgrMJf_harU-rtKqRLzErCMIRs3YvOdVXg"
}
SET payload: {
  "jti": "a125083a-bf61-4e9d-8cb3-3d629b9d00ad",
  "iss": "http://localhost:18080/auth/realms/ssf-demo",
  "iat": 1797009775,
  "sub_id": {
    "session": {
      "format": "opaque",
      "id": "544434bd-bfa5-1ea6-061f-e31634bd3445"
    },
    "format": "complex",
    "user": {
      "sub": "b7462a85-eecc-46e4-b32c-c8c3664b034f",
      "format": "iss_sub",
      "iss": "http://localhost:18080/auth/realms/ssf-demo"
    }
  },
  "events": {
    "https://schemas.openid.net/secevent/caep/event-type/session-revoked": {
      "event_timestamp": 1797009775,
      "reason_admin": {
        "en": "User logout"
      }
    }
  },
  "txn": "ae723e99-0b6f-4b68-8393-56e490b781dd"
}
```

`sub_id` は `complex` 形式で、ユーザー (`iss_sub` 形式: Keycloak の issuer とユーザー ID) とセッション (`opaque` 形式: Keycloak のセッション ID) の組み合わせで対象を表しています。Receiver はこの情報から、自身が保持している該当ユーザー・セッションを特定して失効させることができます。

なお、Verification イベントとは異なり、こちらの SET には `aud` が含まれていません。

### 10. POLL で受け取る

続いて、配信方式に POLL (`urn:ietf:rfc:8936`) を指定した Stream を作成します。

```sh
PSID=$(curl -s -X POST $ISSUER/ssf/streams \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{
    "description": "demo poll stream",
    "delivery": { "method": "urn:ietf:rfc:8936" },
    "events_requested": [
      "https://schemas.openid.net/secevent/caep/event-type/session-revoked"
    ]
  }' | jq -r .stream_id)
```

再度 Account Console にログインして Sign out し、イベントを発生させてから Poll エンドポイントにリクエストします。

```sh
curl -s -X POST "$ISSUER/ssf/streams/poll?stream_id=$PSID" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"returnImmediately":true,"maxEvents":10}' | tee poll.json | jq
```

```json
{
  "sets": {
    "597f5add-9acc-4b89-a5f6-3af2f2dab66d": "eyJhbGciOiJSUzI1NiIsInR5cCIgOiAic2VjZXZlbnQrand0Iiwia2lkIiA6ICJzaVZDZUxqMndkZ3JNSmZfaGFyVS1ydEtxUkx6RXJDTUlSczNZdk9kVlhn..."
  },
  "moreAvailable": false
}
```

RFC 8936 の通り、`sets` は `jti` をキー、SET (JWT) を値とするオブジェクトになっています。SET の中身は PUSH の場合と同じ `session-revoked` イベントです。

Receiver は処理した SET の `jti` を `ack` で通知します。ack 済みの SET は以降の Poll では返却されません。

```sh
JTI=$(jq -r '.sets | keys[0]' poll.json)

curl -s -X POST "$ISSUER/ssf/streams/poll?stream_id=$PSID" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d "{\"returnImmediately\":true,\"maxEvents\":0,\"ack\":[\"$JTI\"]}"
# => {"sets":{}}

curl -s -X POST "$ISSUER/ssf/streams/poll?stream_id=$PSID" \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"returnImmediately":true,"maxEvents":10}'
# => {"sets":{},"moreAvailable":false}
```

:::message
RFC 8936 のリクエストパラメータは `returnImmediately` / `maxEvents` / `ack` / `setErrs` という camelCase で定義されています。SSF の他の API (snake_case) と表記が異なるので注意してください。
:::

## 後片付け

```sh
docker compose down
# PostgreSQL のデータも消す場合
docker volume rm keycloak-db-ssf-data
```

## おわりに

Keycloak の SSF 拡張をローカルで動かし、Keycloak を Transmitter としてログアウトを CAEP の `session-revoked` イベントとして PUSH / POLL で受け取るところまで試しました。PoC ということもあり手を入れる必要はありましたが、Keycloak のイベントリスナーの仕組みに乗せて SSF の Transmitter を実装するイメージを掴むには十分だと思います。

一方で、現時点で Transmitter が配信できるイベントは `session-revoked` と `credential-change` の 2 種類のみで、Stream もインメモリ保持であるなど、実運用で利用するにはまだ発展途上という印象です。

次は caep.dev などの外部 Transmitter と接続し、Keycloak を Receiver として受信したイベントからセッションを失効させるところも試してみたいと思います。

## おまけ: リポジトリそのままでは動かなかった点

執筆時点の main (`b3f05c5`) のままでは Transmitter 側の動作確認がうまくいかず、以下 2 点の修正が必要でした。修正はフォークの [kg0r0/keycloak-ssf-support#1](https://github.com/kg0r0/keycloak-ssf-support/pull/1) にまとめています。

### Stream 作成が HTTP 500 になる

`POST /ssf/streams` を呼ぶと以下の `NullPointerException` が発生します。

```
Error creating stream: java.lang.NullPointerException: Cannot invoke "org.keycloak.sessions.AuthenticationSessionModel.getClient()" because the return value of "org.keycloak.models.KeycloakContext.getAuthenticationSession()" is null
	at com.identitytailor.keycloak.ssf.transmitter.streams.StreamService.createStream(StreamService.java:53)
```

Stream の `aud` に Receiver のクライアント ID を設定するために `session.getContext().getAuthenticationSession()` からクライアントを取得していますが、Bearer トークンで認証された API リクエストでは Authentication Session は存在しないため null になります。Bearer トークンの検証結果 (`AuthResult`) 自体は取得できているので、そのクライアントを `KeycloakContext` にセットし、そこから参照するように修正しました。

```diff java:SharedSignalsRealmResourceProvider.java
         if (auth == null) {
             throw new WebApplicationException(Response.Status.UNAUTHORIZED);
         }
+        // expose the authenticated client (e.g. the SSF receiver) to downstream services
+        session.getContext().setClient(auth.getClient());
         return auth;
```

```diff java:StreamService.java
-        String receiverClientId = session.getContext().getAuthenticationSession().getClient().getClientId();
+        String receiverClientId = session.getContext().getClient().getClientId();
```

### Verification イベントが Receiver に届かない

`POST /ssf/verify` は 204 を返すものの、Receiver には何も届きません。イベント配信処理 (`SecurityEventTokenDeliveryService#deliverEvent`) が **すべての Stream** を対象に `events_requested` でフィルタしており、通常 `events_requested` に含めない Verification イベントが常に捨てられていました。

SSF の Verification は特定の Stream に対して要求するものなので、対象 Stream にのみ、`events_requested` に関わらず配信する `deliverEventToStream()` を追加して `VerificationService` から利用するようにしました。

```diff java:VerificationService.java
-        securityEventTokenDeliveryService.deliverEvent(verificationEventToken);
+        // Verification events are always delivered to the target stream only, see SSF 1.0 "Verification"
+        securityEventTokenDeliveryService.deliverEventToStream(stream, verificationEventToken);
```

## 参考

- [identitytailor/keycloak-ssf-support](https://github.com/identitytailor/keycloak-ssf-support)
- [OpenID Shared Signals Framework Specification 1.0](https://openid.net/specs/openid-sharedsignals-framework-1_0.html)
- [OpenID Continuous Access Evaluation Profile 1.0](https://openid.net/specs/openid-caep-1_0.html)
- [RFC 8417 - Security Event Token (SET)](https://www.rfc-editor.org/rfc/rfc8417)
- [RFC 8935 - Push-Based Security Event Token (SET) Delivery Using HTTP](https://www.rfc-editor.org/rfc/rfc8935)
- [RFC 8936 - Poll-Based Security Event Token (SET) Delivery Using HTTP](https://www.rfc-editor.org/rfc/rfc8936)
