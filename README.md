# jwt · JSON Web Token (HS256) for Kaula

纯 **Kaula** 实现的 JWT 库，符合 [RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519) 与
[RFC 7515](https://datatracker.ietf.org/doc/html/rfc7515)（HS256 签名算法）。
仅依赖 Kaula 标准库（`std.crypto`、`std.encoding`、`std.string`），零第三方依赖、零 C 辅助代码。

## 安装

```bash
# 复用 pkglib 包管理（Gitee/GitHub 并发测速，选最快源）
kaulac pkg add https://github.com/kaula-universe/jwt.git --name jwt
```

## 用法

```kaula
import std.io
import "jwt.kl"

fn main() {
    string secret = std.string.string_create("your-256-bit-secret")
    string payload = std.string.string_create("{\"sub\":\"1234567890\",\"name\":\"John Doe\",\"iat\":1516239022}")

    string token = jwt_sign_hs256(payload, secret)
    std.io.println("token  = ", token)

    std.io.println("verify = ", jwt_verify_hs256(token, secret))
    std.io.println("payload = ", jwt_payload(token))
}
```

## API

| 函数 | 签名 | 说明 |
|------|------|------|
| `jwt_sign_hs256` | `(string payload_json, string secret) -> string` | 用 HS256 生成完整 JWT |
| `jwt_verify_hs256` | `(string token, string secret) -> bool` | 校验签名是否有效 |
| `jwt_payload` | `(string token) -> string` | 提取并 base64url 解码 payload（不校验签名） |

## 测试

`test/test_jwt.kl` 使用 RFC 7515 附录 A.1 的标准测试向量做回归校验。

```bash
kaulac --release -cc gcc -output-dir out -stdlib <stdlib.json路径> test/test_jwt.kl
./out/test_jwt
```

预期输出（与官方测试向量逐字符一致）：

```
match  =  1
verify(正确密钥) =  1
verify(错误密钥) =  0
payload 解码 = {"sub":"1234567890","name":"John Doe","iat":1516239022}
```

## 实现要点

- JWT 签名为「HMAC-SHA256 原始二进制的 base64url」，而非 hex 串的 base64。
  因此先 `hmac_sha256` 得 hex，再 `hex_decode` 还原二进制，最后 `base64_encode`。
- base64url 编码 = 标准 base64 后 `+`→`-`、`/`→`_`、去掉 `=`。
- Kaula 函数返回长字符串时，其 KMM 作用域缓冲区会在函数退出时回卷回收，
  故所有交还调用方的长字符串统一用 `string_clone_global` 转存到幸存段，避免悬垂指针。
