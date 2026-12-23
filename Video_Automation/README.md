# Video_Automation — المونتاج والترجمة والتصدير

المجلد ده قلب الشغل: تركيب الصوت والصور، القص، الترجمة، والتصدير.

## 1) FFmpeg (LGPL-2.1+) — خارج القاعدة
الأداة الأساسية، كل حاجة تقريبًا بتعدي عليها.

```bash
sudo apt install ffmpeg

# تركيب صورة وصوت في فيديو
ffmpeg -loop 1 -i image.png -i voice.wav -c:v libx264 -tune stillimage -c:a aac -shortest out.mp4

# دمج عدة صور مع صوت واحد
ffmpeg -f concat -safe 0 -i list.txt -i voice.wav -c:v libx264 -c:a aac -shortest out.mp4

# حرق الترجمة على الفيديو
ffmpeg -i in.mp4 -vf "subtitles=subs.srt:force_style='FontName=Cairo,FontSize=22'" -c:a copy out.mp4

# تحويل لفيديو عمودي 9:16
ffmpeg -i in.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" -c:a copy vertical.mp4
```

## 2) MoviePy (MIT)
مونتاج بالكود، مفيد لو عايز تعمل نفس الفيديو بعشر نسخ مختلفة.
```bash
pip install moviepy
```

## 3) Auto-Editor (Unlicense) — خارج القاعدة
يقص السكات الصامتة لوحده.
```bash
pip install auto-editor
auto-editor input.mp4 --edit audio:threshold=4%
```

## 4) الترجمة

- Whisper أو WhisperX يطلعوا ملف SRT (شوف مجلد Audio).
- Aegisub (BSD-3 — خارج القاعدة): تحرير وضبط توقيت الترجمة.
- Subtitle Edit (MIT): ترجمة ومزامنة.
- FFmpeg يحرق الترجمة على الفيديو أو يدمجها كملف منفصل.

## 5) إضافات مفيدة

- OBS Studio (GPL-2.0): تسجيل الشاشة والبث.
- Manim (MIT): رسوم متحركة تعليمية.
- Shotcut (GPL-3.0): مونتاج بواجهة رسومية لو محتاج تدخل يدوي.

## قواعد التصدير

| المنصة | المقاس | المعدل |
| --- | --- | --- |
| يوتيوب | 1920×1080 | 30 إطار/ثانية |
| ريلز / شورتس | 1080×1920 | 30 إطار/ثانية |
| لينكدإن | 1920×1080 | 30 إطار/ثانية |
