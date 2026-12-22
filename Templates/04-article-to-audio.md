# خط عمل 4: مقال أو نص لملف صوتي

## الهدف
تحويل مقال أو نص طويل لملف صوتي تسمعه في أي وقت.

## الأدوات
yt-dlp (لو المقال في فيديو)، Ollama (لتلخيص)، Piper أو Kokoro، FFmpeg.

## الخطوات

1. جهّز النص في ملف `script.txt` (UTF-8).

2. لو عايز تلخيص أو تبسيط الأول:
   ```bash
   ollama run llama3.1 "لخّص النص ده في 300 كلمة بأسلوب بسيط"
   ```

3. تحويل لصوت:
   ```bash
   python -m piper --model ar_JO-kareem-medium --output_file article.wav < script.txt
   ```

4. تحويل لـ MP3 مناسب للموبايل:
   ```bash
   ffmpeg -i article.wav -codec:a libmp3lame -b:a 128k article.mp3
   ```

## الناتج
`article.mp3` جاهز للسمع.

## نصايح
- قسّم النص لجمل قصيرة، الصوت بيطلع أوضح.
- الأرقام والرموز بتتقرأ غلط أحيانًا، اكتبها بالحروف.
