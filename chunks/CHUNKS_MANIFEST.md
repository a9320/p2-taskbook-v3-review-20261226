# CHUNKS_MANIFEST · givegpt.rar · base64 分块（9 块）

**目标文件**：`givegpt.rar`，51185 字节，SHA-256 `c4e46aabd3ca7bfe95ede9bb8bf65a70088f126e6e50a778330386c894969159`。
**拼法**：按 part01 → part09 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 68248 个字符的 base64 串；`base64.b64decode(...)` 后应为 51185 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `e3ab0c0e09ca943ca252b83ef3b075c4e305782d28f8e17899ba3097b98277e9` | 6000 | `9a9f19033ed7481decbdebbdb1fde993b263ec240e653f0b606def85b75571c0` |
| `part02.txt` | 8000 | `53adb3903a5ca86210e4acfc555b04e007a0590d40d97cd27bead3c888729266` | 6000 | `c124c30f170ae3d9b836f6e9c87a02c8066189c2cf302a361cdadd5fa3319ac4` |
| `part03.txt` | 8000 | `2d21655d3b9519b9023fac16ae225313c491897b0a504b4540792593648c184f` | 6000 | `5356a44f66180b92bd2a836ca2694a32221b88fef208fbff59e8739967dee31e` |
| `part04.txt` | 8000 | `78a34ea9474afb4f2a649e78dda22732fe9cefadc84dd292d2e4b9ab2ef97395` | 6000 | `37f2318baa5f5d5c69785ac2be04eba570cc7ad145b9a29a00ee65d20b42e2d3` |
| `part05.txt` | 8000 | `4319ed9d3a6937c70dd06f4a2d1bad40ed35b69eb4dd376bb995f4d21fe3c7fd` | 6000 | `f5742de25c5c6ed9d9fea5d3a4a832189e8ff0495470a22900a3fb00ae4844af` |
| `part06.txt` | 8000 | `45daf86749b614ddcfdd0f81da5da6609ed89b0948167655c3cf439aa69ffbf1` | 6000 | `cd6d211c5bc54051f1ff64764b2c3e345a68432fe7fe8ec2e69760efaba444c8` |
| `part07.txt` | 8000 | `e924a0f305f129f5dc0ea6158f40e328e34aec12fb5c76338bf1f8e4e7279ece` | 6000 | `873dff3314494313d6b849e2a2f9c42802f7f9eaec41481222eb3988659bfd23` |
| `part08.txt` | 8000 | `23463b4164916eea91e839de64e8210cb16aa3e8cdd2b994431ebb2d65df45ba` | 6000 | `054b5be10ac2d95f6dd820c2110d16780c96223dcfa3d64b6893451e363fc345` |
| `part09.txt` | 4248 | `8c9b0319e8d3ffe03ffbfc64f5d36de117e62994b61c160c6c9e669ac818d3ec` | 3185 | `9fd44b783b9eb2db026a1c563f430ce7480a47514da1d631fcfa655699711ef7` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "e3ab0c0e09ca943ca252b83ef3b075c4e305782d28f8e17899ba3097b98277e9", "decoded_bytes": 6000, "decoded_sha256": "9a9f19033ed7481decbdebbdb1fde993b263ec240e653f0b606def85b75571c0"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "53adb3903a5ca86210e4acfc555b04e007a0590d40d97cd27bead3c888729266", "decoded_bytes": 6000, "decoded_sha256": "c124c30f170ae3d9b836f6e9c87a02c8066189c2cf302a361cdadd5fa3319ac4"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "2d21655d3b9519b9023fac16ae225313c491897b0a504b4540792593648c184f", "decoded_bytes": 6000, "decoded_sha256": "5356a44f66180b92bd2a836ca2694a32221b88fef208fbff59e8739967dee31e"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "78a34ea9474afb4f2a649e78dda22732fe9cefadc84dd292d2e4b9ab2ef97395", "decoded_bytes": 6000, "decoded_sha256": "37f2318baa5f5d5c69785ac2be04eba570cc7ad145b9a29a00ee65d20b42e2d3"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "4319ed9d3a6937c70dd06f4a2d1bad40ed35b69eb4dd376bb995f4d21fe3c7fd", "decoded_bytes": 6000, "decoded_sha256": "f5742de25c5c6ed9d9fea5d3a4a832189e8ff0495470a22900a3fb00ae4844af"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "45daf86749b614ddcfdd0f81da5da6609ed89b0948167655c3cf439aa69ffbf1", "decoded_bytes": 6000, "decoded_sha256": "cd6d211c5bc54051f1ff64764b2c3e345a68432fe7fe8ec2e69760efaba444c8"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "e924a0f305f129f5dc0ea6158f40e328e34aec12fb5c76338bf1f8e4e7279ece", "decoded_bytes": 6000, "decoded_sha256": "873dff3314494313d6b849e2a2f9c42802f7f9eaec41481222eb3988659bfd23"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "23463b4164916eea91e839de64e8210cb16aa3e8cdd2b994431ebb2d65df45ba", "decoded_bytes": 6000, "decoded_sha256": "054b5be10ac2d95f6dd820c2110d16780c96223dcfa3d64b6893451e363fc345"}, {"part": "part09.txt", "chars": 4248, "text_sha256": "8c9b0319e8d3ffe03ffbfc64f5d36de117e62994b61c160c6c9e669ac818d3ec", "decoded_bytes": 3185, "decoded_sha256": "9fd44b783b9eb2db026a1c563f430ce7480a47514da1d631fcfa655699711ef7"}]
```

