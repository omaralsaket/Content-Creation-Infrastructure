# Visuals — الصور والمصغّرات

دور المجلد: تجهيز الصور اللي بتظهر في الفيديو، والصورة المصغّرة اللي بتوقف المشاهد.

## الأدوات

| الأداة | الترخيص | دورها |
| --- | --- | --- |
| [Pillow](https://github.com/python-pillow/Pillow) | MIT-CMU | قص، تحجيم، وكتابة نص على الصورة |
| [arabic-reshaper + python-bidi](https://github.com/mpcabd/python-arabic-reshaper) | MIT / LGPL-3.0 | نص عربي موصول وبالاتجاه الصح جوه Pillow |
| [rembg](https://github.com/danielgatis/rembg) | MIT | إزالة الخلفية |
| [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | BSD-3-Clause | تكبير الصور 4× بجودة |
| [Diffusers](https://github.com/huggingface/diffusers) | Apache-2.0 | توليد صور بكود بايثون |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | GPL-3.0 | توليد صور بواجهة بصرية |
| [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) | MIT | توليد صور على المعالج من غير كارت (غير مجرّب) |
| [Manim](https://github.com/ManimCommunity/manim) | MIT | موشن جرافيك بالكود للشورتات اللي فيها شرح أو أرقام |

## إزاي بنستخدمها

1. مقاس الصورة المصغّرة للفيديو الرأسي: 1080×1920، والمنطقة الآمنة من فوق ومن تحت حوالي 200 بكسل في كل اتجاه عشان أزرار التطبيق.
2. العنصر الأساسي بيتقص بـ rembg، وبعدها بيتحط على خلفية بلون واحد أو صورة.
3. النص بيتكتب بـ Pillow بخط عربي واضح، وحجم كبير يبان على الموبايل.
4. لو الصورة صغيرة، Real-ESRGAN بيكبّرها قبل ما تحط عليها نص.

## أوامر جاهزة

```bash
# إزالة الخلفية
rembg i subject.jpg subject.png

# تكبير صورة صغيرة
python inference_realesrgan.py -n RealESRGAN_x4plus -i small.jpg

# تجهيز صورة بمقاس الشورت
python -c "from PIL import Image; Image.open('subject.png').convert('RGBA').resize((1080,1920)).save('thumb_bg.png')"
```

## ملاحظات

- الخط العربي: استخدم خط مرخّص للاستخدام التجاري، ومتستخدمش خط منسوخ من موقع. ولازم النص يتوصل بالاتجاه الصح (arabic-reshaper + python-bidi) وإلا الحروف بتطلع مقطّعة.
- الصور المتحركة بالكود (Manim) والصورة المولّدة على المعالج (stable-diffusion.cpp) مسجّلين هنا كخيارات، ومحتلهمش مكان الصورة الحقيقية في حلقة بسيطة.
- الصور المولّدة: راجع ترخيص الموديل قبل الاستخدام التجاري. Diffusers نفسه Apache-2.0، لكن الموديل ممكن يكون غير تجاري.
- مش لازم توليد صور في كل حلقة. صورة حقيقية واحدة قوية بتغلب عشرة مولّدين.
