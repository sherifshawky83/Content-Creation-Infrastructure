# خط عمل 2: ريلز / شورتس عمودي بترجمة محروقة

## الهدف
فيديو عمودي 1080×1920، من 20 لـ 60 ثانية، بترجمة ظاهرة في النص.

## الأدوات
Ollama، Piper، Whisper، FFmpeg.

## الخطوات

1. سكريبت قصير (60–90 كلمة) من Ollama.

2. صوت:
   ```bash
   python -m piper --model ar_JO-kareem-medium --output_file voice.wav < script.txt
   ```

3. صورة خلفية واحدة (أو فيديو خلفية):
   ```bash
   ffmpeg -loop 1 -i bg.png -i voice.wav -c:v libx264 -tune stillimage -c:a aac -shortest -shortest base.mp4
   ```

4. ترجمة:
   ```bash
   whisper voice.wav --language ar --output_format srt --word_timestamps True
   ```

5. تحويل لعمودي + حرق الترجمة في خطوة واحدة:
   ```bash
   ffmpeg -i base.mp4 -vf "scale=1080:-2,crop=1080:1920,subtitles=voice.srt:force_style='FontName=Cairo,FontSize=26,Outline=2'" \
     -c:v libx264 -pix_fmt yuv420p -c:a aac final_vertical.mp4
   ```

## الناتج
`final_vertical.mp4` بمقاس 1080×1920.

## نصايح
- خلي أول 3 ثواني هي أهم جملة.
- حجم خط الترجمة لا يقل عن 24.
- جرّب الترجمة على أول 5 ثواني قبل التصدير الكامل.
