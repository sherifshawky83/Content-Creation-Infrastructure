# Audio — الصوت والتعليق

المجلد ده فيه كل حاجة ليها علاقة بالصوت: تحويل النص لصوت، تنظيف التسجيل، وتفريغ الكلام لنص.

## 1) تحويل النص لصوت (TTS)

### Piper (MIT)
سريع وخفيف، مناسب للفيديوهات الطويلة.

```bash
pip install piper-tts
# تحميل صوت عربي
python -m piper.download_voices ar_JO-kareem-medium
# تحويل ملف نص لصوت
python -m piper --model ar_JO-kareem-medium --output_file voice.wav < script.txt
```

### Kokoro (Apache-2.0)
جودة أعلى، مناسب للفيديوهات القصيرة والإعلانات.

```bash
pip install kokoro soundfile
```

### Coqui TTS (MPL-2.0) — خارج القاعدة
أصوات متعددة ولغات كتير، وإمكانية تدريب صوت.

```bash
pip install TTS
tts --text "النص هنا" --out_path out.wav
```

## 2) تفريغ الكلام لنص (Transcription)

### Whisper (MIT)
```bash
pip install -U openai-whisper
whisper voice.mp3 --language ar --model medium --output_format srt
```

### faster-whisper (MIT)
نفس الدقة بس أسرع وأخف على الذاكرة.
```bash
pip install faster-whisper
```

### WhisperX (BSD-2) — خارج القاعدة
تفريغ بتوقيت دقيق لكل كلمة، مناسب للترجمة المحروقة على الفيديو.
```bash
pip install whisperx
```

## 3) تنظيف الصوت

### Demucs (MIT)
يفصل الصوت عن الموسيقى والضوضاء.
```bash
pip install -U demucs
demucs --two-stems=vocals input.mp3
```

### RNNoise (BSD-3) — خارج القاعدة
إزالة ضوضاء الخلفية من التسجيل.

### Audacity (GPL-3.0)
تحرير يدوي: قص، إزالة نويز، ضبط المستوى.
```bash
sudo apt install audacity
```

### SoX (GPL-2.0)
تحويل وتقطيع وضبط الصوت بالأوامر.
```bash
sox input.wav -r 48000 -c 1 output.wav
```

## الترتيب الموصى به

تسجيل أو TTS → تنظيف بـ Demucs أو RNNoise → ضبط المستوى في Audacity → تفريغ بـ Whisper لو محتاج ترجمة.
