# inflate-resonance

> **反压缩膨胀 × 信号与系统共振对焦 × RFC 1951 副信道门槛实验**  
> Inspired by [Henglie/Evihcra](https://github.com/Henglie/Evihcra)

🌐 **在线交互演示 / Live Demo**: https://noir406.github.io/inflate-resonance/  
*(单文件纯前端离线实现，所有 DEFLATE 解析、副信道提取与音频 DSP 均在浏览器本地完成)*

---

## 核心机制：A + B 双锁联动（不到 150% 膨胀角无法无损还原）

用 **WinRAR / 7-Zip / Python `zipfile`** 正常解压本实验产出的压缩包完全合规，但直接解压得到的只是：
- 一张白底诱饵 / 黑底模糊的幻影坦克底图 `rick_tank_base.png`；
- 一段 600 Hz 低通闷响（SNR `2.1 dB`）且做了 `2/3x` 时间预压缩（1.5x 加速变调）的底轨音频 `rick_base.wav`。

只有把压缩包的 **DEFLATE 膨胀倍率**拉到共振点，两个独立门限才会同时解锁：

### Gate B · 离散副信道带宽门槛（RFC 1951 §3.2.4）
- 真正的高频人声残差（将 SNR 从 `2.1 dB` 恢复至 `13.2 dB`）与高清锐化显影图被打包进带 CRC32 校验的 `EVCB` 容器（`14,210 B`），编码进 **RFC 1951 合法 Stored 块**的两个标准解压器会直接丢弃的自由度：
  1. Stored 块头字节的 **高 5 bit 对齐忽略位**（RFC 1951 §3.2.4）
  2. 块数据长度的 **低 4 bit**（`LEN = 1 + nibble ∈ [1..16]`）
- 每块合法携带 `9 bit` 副信道并产生 `+5 B` DEFLATE 膨胀开销 → 物理上至少需要 `12,632` 个 Stored 块，将无损重构门槛锁死在 **`147.74%`**。
- 低于门槛时副信道被物理截断、CRC32 失败；超过门槛（过采样区）则持续保持 100% 无损。

### Gate A · 连续信号共振角对焦
- 解码器直接读取当前 `.zip` 的实测膨胀率 $R = \text{comp\_size} / \text{uncomp\_size}$，作为音频逆拉伸倍率（支持 **Lanczos-3 Sinc / WSOLA / STFT Phase Vocoder** 三引擎实时切换）与幻影坦克的逐行相位解错切角。
- 仅当 $R = 150.0\%$ 时，$1.50 \times \frac{2}{3} = 1.000$，时间轴、音高与画面错切同时归零锁焦。

---

## 快速体验

1. 打开在线演示页面（或本地直接双击 `index.html`），保持左侧**黑底**，将右侧膨胀率从 `100%` 拖到 **`150%`** 并点击播放：
   - **`100% ~ 147%`**：B 路截断（闷响 + 糊图）+ A 路欠焦（快进变调 + 斜切错位）
   - **`150.0%`**：**A + B 双绿灯共振锁焦**（600 Hz 以上频谱炸开、原调原速高清人声 + 锐利幻影坦克）
   - **`151% ~ 250%`**：B 路过采样依然无损高清，A 路拧过头继续慢放与反向错切
2. 也可直接下载仓库内预置的两个真实合规对照包，用 WinRAR 校验合法性后再拖回页面实测：
   - [`samples/rick_under_125pct.zip`](samples/rick_under_125pct.zip)（125% 欠膨胀对照包：WinRAR 正常解压，页面实测 B 路截断）
   - [`samples/rick_resonance_150pct.zip`](samples/rick_resonance_150pct.zip)（150% 共振满载包：WinRAR 正常解压，页面 A+B 双绿灯解锁）
3. 支持下载 `rick_base.wav` 喂给真实的 **[Henglie/Evihcra](https://github.com/Henglie/Evihcra)** 重新膨胀后拖回页面，实时读取外部 ZIP 中央目录膨胀率并联动 A 路共振对焦。

---

## 衍生实验：两面派噪声锁（可否认加密 · File-as-Key）

同一份无密码、香农熵 `~8.00 bit/B` 的均匀噪声载体，插不同普通文件当钥匙分别解出两套完全不同的音画（支持浏览器本地 DIY 锻造）：

- **雪花 PNG 双钥匙 + 零冗余 1× 完美保密 OTP 实验室**：https://noir406.github.io/inflate-resonance/dual-lock.html
- **三面派 MP4 噪声锁实验室（ISOBMFF `uuid` 盒，双击正常播视频 + 双钥匙变脸双 MP4）**：https://noir406.github.io/inflate-resonance/mp4-lock.html
- 预置对照样本：[`samples/dual_noise_lock_pack.zip`](samples/dual_noise_lock_pack.zip) · [`samples/triple_face_carrier.mp4`](samples/triple_face_carrier.mp4) · [`samples/key_A_sun.png`](samples/key_A_sun.png) · [`samples/key_B_moon.png`](samples/key_B_moon.png)
- **CDMA 4× 膨胀正交滤波器实验室（无密码纯线性代数内积消零）**：https://noir406.github.io/inflate-resonance/cdma-filter.html （对照包：[`samples/cdma_4x_inflated.zip`](samples/cdma_4x_inflated.zip)）
