# 拼音唱词实验室 · Pinyin Singing Lab

100% 离线、零依赖单文件 HTML。

两种模式：
- 共振峰电子歌声：拼音合成歌声
- 自定义人声/拼音音频采样变调：录自己的声音，按音符变调唱

内置示例曲（含《茉莉花》）。

后续迭代：更自然的共振峰、更多示例曲、与音乐盒/编译器联动。

MIT License

v5：中英双语、主简谱框直贴两行对照谱自动解析、OfflineAudioContext 导出 44.1kHz WAV、导出词谱 TXT。本地离线 vendor/pinyin-pro.js（pinyin-pro 3.18.2，MIT），汉字转拼音优先 window.pinyinPro，内置映射降级回退。任意新中文歌词直贴即唱。
