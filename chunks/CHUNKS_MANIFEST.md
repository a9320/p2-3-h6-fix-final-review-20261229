# CHUNKS_MANIFEST · givegpt.rar · base64 分块（5 块）

**目标文件**：`givegpt.rar`，29937 字节，SHA-256 `7e69e9a15fd9d14311fba214ce5939760537b8bc739bac98d9d04b170e73c0a3`。
**拼法**：按 part01 → part05 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 39916 个字符的 base64 串；`base64.b64decode(...)` 后应为 29937 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `8e40a155d6b7b08cc62eff4f1789efa51f4af64dea9acabb731c1d9399e26cfe` | 6000 | `008362bd6e988483cda0e9332c5afb83846b1cf0e0f2f806182c3cce184e17df` |
| `part02.txt` | 8000 | `a9040d1163735d03d203acd9bbd0d9b2b884096db3ac82c43e75cb6c54774f01` | 6000 | `4af08cbdf1dc55f95f5b46842c80620dc9afc1aa7af605f3172796553f7a2b2e` |
| `part03.txt` | 8000 | `c885c67bc4e58b47b23fd590b9838a7011a607ca305ee4e56cff9260629cb4cc` | 6000 | `b43e62a08f87dbb7c9ca5e7cf48639de812bdcf0ec6fc64260395e87b89b3745` |
| `part04.txt` | 8000 | `d893553d5f51c8111c44794f357931eb099e573d44299f58f4fd1cd7d327adea` | 6000 | `d1900870d7feaae9432d9c9ed1566aa3cb69630f0986f73df2ec27204aeae99e` |
| `part05.txt` | 7916 | `2fbbc370f7ebd2fc3239c72696b32fbea16319dba3d5de32d22cdb544eb90f28` | 5937 | `bf5b57532ed8640aa626cfa5b7cf44382d23f08adf16c53bb8d884e4b2ab1e92` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "8e40a155d6b7b08cc62eff4f1789efa51f4af64dea9acabb731c1d9399e26cfe", "decoded_bytes": 6000, "decoded_sha256": "008362bd6e988483cda0e9332c5afb83846b1cf0e0f2f806182c3cce184e17df"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "a9040d1163735d03d203acd9bbd0d9b2b884096db3ac82c43e75cb6c54774f01", "decoded_bytes": 6000, "decoded_sha256": "4af08cbdf1dc55f95f5b46842c80620dc9afc1aa7af605f3172796553f7a2b2e"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "c885c67bc4e58b47b23fd590b9838a7011a607ca305ee4e56cff9260629cb4cc", "decoded_bytes": 6000, "decoded_sha256": "b43e62a08f87dbb7c9ca5e7cf48639de812bdcf0ec6fc64260395e87b89b3745"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "d893553d5f51c8111c44794f357931eb099e573d44299f58f4fd1cd7d327adea", "decoded_bytes": 6000, "decoded_sha256": "d1900870d7feaae9432d9c9ed1566aa3cb69630f0986f73df2ec27204aeae99e"}, {"part": "part05.txt", "chars": 7916, "text_sha256": "2fbbc370f7ebd2fc3239c72696b32fbea16319dba3d5de32d22cdb544eb90f28", "decoded_bytes": 5937, "decoded_sha256": "bf5b57532ed8640aa626cfa5b7cf44382d23f08adf16c53bb8d884e4b2ab1e92"}]
```

