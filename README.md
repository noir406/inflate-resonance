# inflate-resonance

> **反压缩膨胀 × 信号与系统 × 正交滤波 × 可否认噪声锁 —— 纯前端离线交互实验合集**  
> Inspired by [Henglie/Evihcra](https://github.com/Henglie/Evihcra) · 姊妹项目：[noir406/zip-player](https://github.com/noir406/zip-player)（6,964 层套娃 ZIP 30FPS 播放 Bad Apple!!）

---

## 🌐 在线实验导航（纯前端本地运算，打开即玩）

| 实验模块 | 在线直达链接 | 核心原理与玩法 |
|---|---|---|
| **① A+B 膨胀共振双锁** | https://noir406.github.io/inflate-resonance/ | **RFC 1951 副信道带宽门槛（147.7%）× 连续共振角（150.0%）**：低于门槛残差物理截断、高于门槛过采样无损，仅 150% 音画同时锁焦；支持拖入真实 `Evihcra` 压缩包联动测倍率 |
| **② CDMA 4× 正交滤波器** | https://noir406.github.io/inflate-resonance/cdma-filter.html | **零密码黑盒 · 纯线性代数内积消零**：用 4× 膨胀扩出 4 维 Walsh-Hadamard 正交空间，把 **Rickroll ($a$) + Bad Apple!! ($b_1$) + 哈基米 ($b_2$) + 曼波 ($b_3$)** 四路音画混成一体；手拧 4 维滤波器 $c=[c_0,c_1,c_2,c_3]$，当 $\langle c,b_i\rangle=0$ 时 Web Audio 硬件反相消零，纯净滤出目标，且支持浏览器现场替换任意音画 |
| **③ 两面派噪声锁（PNG + OTP）** | https://noir406.github.io/inflate-resonance/dual-lock.html | **任意文件即钥匙 + 可否认加密**：同一块 `~8.00 bit/B` 雪花 PNG，不插钥匙听原版白噪声；插钥匙 A/B 实时演示 `0%→100%` 渐进消噪显影两套不同音画；附**零冗余 1× 完美保密 OTP** 与浏览器 DIY 工坊 |
| **④ 三面派 MP4 噪声锁** | https://noir406.github.io/inflate-resonance/mp4-lock.html | **ISOBMFF `uuid` 盒三面载体**：系统播放器双击正常播表层视频，拖进网页插钥匙 A 播 Rickroll MP4、插钥匙 B 播 Bad Apple!! MP4；附浏览器 DIY 三面 MP4 工坊 |

---

## 核心思路一览

### 1. A + B 膨胀共振双锁（`index.html`）
- **WinRAR / 7-Zip 合规解压**：只得到黑底糊化幻影坦克 `rick_tank_base.png` + 600 Hz 低通闷响且 `2/3x` 预加速的 `rick_base.wav`。
- **Gate B（离散副信道门槛）**：把 `14,210 B` 的高频人声残差与锐化层藏进 RFC 1951 §3.2.4 Stored 块的 5-bit 对齐忽略位 + 4-bit 块长（`LEN ∈ [1..16]`），每块合法藏 9 bit，物理门槛锁死在 `147.74%`。
- **Gate A（连续共振角）**：拿实测膨胀率 $R = \text{comp\_size}/\text{uncomp\_size}$ 直接当逆拉伸与相位解错切旋钮（支持 Lanczos-3 Sinc / WSOLA / STFT Phase Vocoder），仅 $R = 150.0\%$ 时 $1.50 \times \frac{2}{3} = 1.000$ 锁焦。

### 2. CDMA 4× 膨胀正交滤波（`cdma-filter.html`）
- **不压缩包体积膨胀 $M$ 倍 $\equiv$ CDMA 扩频因子 $SF = M$**：将 1 维信道扩成 $M=4$ 维正交子空间 $\mathbb{R}^4$，用 $4\times 4$ Walsh-Hadamard 正交基混叠 4 路音画：
  $$y = \frac{1}{4}\bigl(a\cdot w_0 + b_1\cdot w_1 + b_2\cdot w_2 + b_3\cdot w_3\bigr)$$
- 拿任意与 $b_1, b_2, b_3$ 正交的滤波器向量 $c$ 做内积 $\langle c, y\rangle$，三路干扰项因 $\langle c, w_i\rangle = 0$ 严格消零，无损恢复目标 $a$；拖动任意一维旋钮偏离正交点，可实时看到/听到多路串台泄漏。

### 3. 两面派 / 三面派可否认噪声锁（`dual-lock.html` & `mp4-lock.html`）
- **零密码弹窗**：压缩包 / PNG / MP4 容器均不设加密头标记；
- **任意正常文件即钥匙**：拿任意普通文件的 SHA-256 驱动 RFC 8439 ChaCha20 对交错双槽消噪；交出钥匙 A 可完整解出合理 A 面，而另一半交错字节保持 `~8.00 bit/B` 均匀白噪声，数学上无法证明 B 面存在；
- **零冗余 1× OTP 模式**：单张等体积随机锁板 $C$ 与两把互补雪花钥匙 $K_A = (C - M_A)\bmod 256$、$K_B = (C - M_B)\bmod 256$，展示信息论级别的绝对可否认性。

---

## 📦 仓库内预置对照样本（`samples/`）

| 文件 | 用途 |
|---|---|
| [`samples/rick_under_125pct.zip`](samples/rick_under_125pct.zip) | 125% 欠膨胀对照包（WinRAR 正常解压，主页实测 Gate B 截断） |
| [`samples/rick_resonance_150pct.zip`](samples/rick_resonance_150pct.zip) | 150% 共振满载包（WinRAR 正常解压，主页实测 A+B 双绿灯解锁） |
| [`samples/cdma_4x_inflated.zip`](samples/cdma_4x_inflated.zip) | 4× 膨胀 CDMA 压缩包（含 44.1 kHz 4-chip 混合 WAV + 图像码片） |
| [`samples/dual_noise_lock_pack.zip`](samples/dual_noise_lock_pack.zip) | 无密码双面雪花锁包（含 `dual_lock.png` + `key_A_sun.png` + `key_B_moon.png`） |
| [`samples/triple_face_carrier.mp4`](samples/triple_face_carrier.mp4) | 100% 可播放的三面派合法 MP4 载体（配 `samples/key_A_sun.png` / `key_B_moon.png`） |

---

## License & Acknowledgments

- 代码采用 **MIT License** 开源，欢迎交流与二创，引用请注明原仓库：`https://github.com/noir406/inflate-resonance`。
- 反压缩与 DEFLATE 协议自由度实验受 [Henglie/Evihcra](https://github.com/Henglie/Evihcra) 启发。
