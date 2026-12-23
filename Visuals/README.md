# Visuals — الصور والتصميم

المجلد ده بيغطي توليد الصور، إزالة الخلفية، التكبير، وتحرير الصور والرسومات.

## 1) توليد الصور من نص

### ComfyUI (GPL-3.0)
سير عمل مرن، بيتحكم في كل خطوة.
```bash
git clone https://github.com/comfyanonymous/ComfyUI
cd ComfyUI && pip install -r requirements.txt
python main.py
```

### Stable Diffusion WebUI (AGPL-3.0)
واجهة بسيطة لتوليد الصور.
```bash
git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui
cd stable-diffusion-webui && ./webui.sh
```

### Fooocus (GPL-3.0)
توليد صور من غير إعدادات معقدة، مناسب للسرعة.
```bash
git clone https://github.com/lllyasviel/Fooocus
cd Fooocus && python entry_with_update.py
```

### FLUX.1-schnell (Apache-2.0)
موديل سريع مفتوح، بيتشغل جوه ComfyUI.

## 2) إزالة الخلفية

### rembg (MIT)
```bash
pip install rembg
rembg i product.jpg product_no_bg.png
```

## 3) تكبير الصور

### Real-ESRGAN (BSD-3) — خارج القاعدة
تكبير بدون فقدان جودة، مفيد لصور المنتجات والثمبنيل.

## 4) تحرير وتصميم

- GIMP (GPL-3.0): تحرير صور كامل.
- Krita (GPL-3.0): رسم وتحرير رسومات.
- Inkscape (GPL-2.0): رسومات فيكتور و SVG (لوجوهات وأيقونات).
- ImageMagick (ImageMagick License — خارج القاعدة): تحويل وتغيير مقاسات بالأوامر.
  ```bash
  magick input.png -resize 1080x1080 output.png
  ```
- Pillow (MIT-CMU): معالجة صور من بايثون.

## مقاسات مهمة

| الاستخدام | المقاس |
| --- | --- |
| ثمبنيل يوتيوب | 1280×720 |
| صورة إنستجرام مربعة | 1080×1080 |
| ريلز / شورتس | 1080×1920 |
| غلاف فيسبوك | 820×312 |
