# خط عمل 5: صور منتجات بخلفية شفافة

## الهدف
صور منتجات بخلفية شفافة ومقاس واحد، جاهزة للمتجر أو السوشيال.

## الأدوات
rembg، Real-ESRGAN، ImageMagick.

## الخطوات

1. إزالة الخلفية:
   ```bash
   pip install rembg
   rembg i product.jpg product_nobg.png
   ```

2. دفعة كاملة مرة واحدة:
   ```bash
   rembg p ./input ./output
   ```

3. تكبير لو الصورة صغيرة (Real-ESRGAN)، أو مقاس موحد بـ ImageMagick:
   ```bash
   magick product_nobg.png -resize 1080x1080 -background none -gravity center -extent 1080x1080 final.png
   ```

4. مراجعة سريعة: تتأكد إن الحواف نضيفة وإن مفيش جزء اتقطع.

## الناتج
`final.png` بمقاس 1080×1080 بخلفية شفافة.

## نصايح
- صوّر المنتج على خلفية سادة فاتحة، النتيجة تطلع أنضف.
- خلّي مساحة فاضية حوالين المنتج عشان يبان في الإطار.
