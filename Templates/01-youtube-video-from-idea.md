# خط عمل 1: فيديو يوتيوب من فكرة

## الهدف
فيديو 3–5 دقايق بصور وفواصل وتعليق صوتي، جاهز للرفع.

## الأدوات
Ollama، Piper أو Kokoro، ComfyUI أو Fooocus، FFmpeg.

## الخطوات

1. الفكرة والسكريبت:
   ```bash
   ollama run llama3.1
   ```
   اطلب منه 10 أفكار، تختار واحدة، وبعدين تطلب السكريبت مقسّم بعناوين ومدد.

2. تحويل السكريبت لصوت:
   ```bash
   python -m piper --model ar_JO-kareem-medium --output_file voice.wav < script.txt
   ```

3. توليد صورة لكل جزء من السكريبت (في ComfyUI أو Fooocus)، وتسمّيها بالترتيب:
   `01.png`، `02.png`، `03.png`...

4. تجهيز قائمة الصور:
   ```bash
   for f in *.png; do echo "file '$f'" >> list.txt; done
   ```

5. تركيب الصور مع الصوت:
   ```bash
   ffmpeg -f concat -safe 0 -i list.txt -i voice.wav \
     -c:v libx264 -pix_fmt yuv420p -c:a aac -shortest -r 30 video.mp4
   ```

6. الترجمة (اختياري):
   ```bash
   whisper voice.wav --language ar --output_format srt
   ffmpeg -i video.mp4 -vf "subtitles=voice.srt:force_style='FontName=Cairo,FontSize=22'" -c:a copy final.mp4
   ```

## الناتج
ملف `final.mp4` بمقاس 1920×1080 وصوت وترجمة.

## نصايح
- خلي مدة كل صورة على الشاشة مناسبة لجملة واحدة.
- جرّب الصوت على أول 20 ثانية قبل ما تعمل الفيديو كله.
- احفظ السكريبت في ملف نصي، هتحتاجه في الوصف والهاشتاجات.
