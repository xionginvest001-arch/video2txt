# video2txt
把语音视频文件或者网络链接转换成字幕，分不同角色


  启动方式

  # 方式1: 双击 run.bat
  # 方式2: 命令行
  venv\Scripts\activate
  python main.py

  需要你手动做的事情

  1. 安装 FFmpeg（必需！音频/视频提取依赖）：
    - 下载: https://ffmpeg.org/download.html
    - Windows 安装后将 ffmpeg.exe 所在目录添加到系统 PATH
  2. HuggingFace Token（可选，说话人识别需要）：
    - 在设置 → 说话人识别标签页中配置
    - 未配置时所有语音归为单说话人

  3. 测试: 拖放一段多人对话的 mp3/mp4 文件，点击"开始处理"。
  
  4. （可选）设置你的大模型的 API_KEY。默认是deepseek，你也可以在代码内修改其他模型接口。

  处理流程

  音频/视频 → 提取16kHz WAV → VAD语音检测 → faster-whisper转录 → pyannote说话人分离 → 时间对齐 → DeepSeek LLM智能标注(男一/女二) → 导出SRT/VTT/TXT
