# خط عمل 3: بودكاست نضيف + نص مفرّغ

## الهدف
تسجيل صوت نضيف بدون ضوضاء، ومعاه نص مفرّغ جاهز للنشر.

## الأدوات
Audacity، Demucs، RNNoise، faster-whisper.

## الخطوات

1. تسجيل الصوت (Audacity أو أي مسجل).

2. فصل الصوت عن أي موسيقى أو ضوضاء:
   ```bash
   demucs --two-stems=vocals recording.mp3
   ```
   الناتج في مجلد `separated/`، تاخد ملف `vocals.wav`.

3. ضبط المستوى والقصة النهائية في Audacity: تصدير WAV بجودة 48kHz.

4. تفريغ:
   ```bash
   pip install faster-whisper
   ```
   وبايثون:
   ```python
   from faster_whisper import WhisperModel
   model = WhisperModel("medium")
   segments, info = model.transcribe("vocals.wav", language="ar")
   with open("transcript.txt", "w", encoding="utf-8") as f:
       for s in segments:
           f.write(s.text.strip() + "\n")
   ```

5. لو محتاج توقيت للفيديو:
   ```bash
   whisper vocals.wav --language ar --output_format srt
   ```

## الناتج
`vocals.wav` + `transcript.txt` + `vocals.srt`.

## نصايح
- سجّل في مكان هادي، التنقية بتساعد بس مش بتصنع صوت من العدم.
- خلي موديل التفريغ `medium` أو `large` للعربي، `small` بيغلط أكتر.
