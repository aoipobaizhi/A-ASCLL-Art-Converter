# A-ASCLL-Art-Converter
这是一个可以把图片转换为字符画的前端工具.


（ai太好用了你知道吗）

立刻体验→
# [web体验](https://git.624316.xyz/)
୧(´▽`★)୭
## 核心功能
- 拖拽/点击上传图片(复制也可以)
- 8 种渲染风格：经典ASCII、方块像素、线稿素描、数字矩阵、密集细节、盲文点阵、极简线条、Emoji方块
- 彩色模式（保留原图颜色，Canvas 渲染）
- 导出格式：.txt、 .ansi、.html


## 技术要点

### 渲染管线
1. drawImage → 缩放到目标尺寸
2. convertToGrayscale → 灰度提取
3. detectEdges（仅线稿风格）→ Sobel 边缘检测
4. applyContrast → 对比度调整
5. 字符映射：灰度 0~255 → 字符集索引
6. 输出：纯文本 / ANSI / Canvas（渲染器） / HTML

### Canvas 彩色渲染（drawToCanvas）
- 使用 measureText 获取设备真实字符宽度（兼容手机）
- 离屏 Canvas 预渲染字符掩码（每个字符只渲染一次）
- fillRect 铺深色背景 → ImageData 叠加彩色字符像素
- 单次 putImageData 输出
- CSS width/height 控制显示尺寸

### ANSI 输出（renderANSI）
- 批量合并同色相邻字符（大幅压缩输出体积）
- 适用于 Windows Terminal / iTerm2 / kitty 等真彩色终端




  起初只是想把一张图片转化为字符画，于是诞生了leimu_ascii~



  ( ⌯' '⌯)


