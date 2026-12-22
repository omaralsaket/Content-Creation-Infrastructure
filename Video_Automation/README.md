# Video_Automation — المونتاج والترجمة

دور المجلد: تجميع الفيديو النهائي بالأوامر: قص، تركيب، ترجمة محروقة، وتصدير رأسي.

## الأدوات

| الأداة | الترخيص | دورها |
| --- | --- | --- |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) | LGPL-2.1+ / GPL-2.0+ | المحرك الأساسي لكل عملية على الصوت والفيديو |
| [MoviePy](https://github.com/Zulko/moviepy) | MIT | مونتاج ببايثون لما المنطق يبقى معقّد |
| [auto-editor](https://github.com/WyattBlue/auto-editor) | Unlicense | قص الصمت تلقائيًا |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Unlicense | تنزيل محتواك من المنصات |
| [PySceneDetect](https://github.com/Breakthrough/PySceneDetect) | BSD-3-Clause | تقسيم الفيديو لمشاهد وتوقيتات |
| [pysubs2](https://github.com/tkarabela/pysubs2) | MIT | تحويل SRT لـ ASS وتنسيق الترجمة العربية |
| [Argos Translate](https://github.com/argosopentech/argos-translate) | MIT | ترجمة offline على المعالج |

## إزاي بنستخدمها

1. auto-editor بيشيل السكتات، فيقلّل طول التسجيل من غير ما يغيّر الكلام.
2. FFmpeg بيقص المقاطع ويجمّعها ويحوّل المقاس لـ 1080×1920.
3. الترجمة بتتحوّل لـ ASS بـ pysubs2 (خط وحجم وحدود مظبوطة للعربي)، وبعدها بتتحرق بـ FFmpeg.
4. لو الفيديو طويل، PySceneDetect بيطلّع المشاهد الأول، والاختيار بيحصل من قائمة مش من مشاهدة كاملة.
5. MoviePy لما نحتاج تركيب طبقات كتير أو حركة معقّدة.

## أوامر جاهزة

```bash
# تصدير رأسي 1080×1920
ffmpeg -i in.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920" -c:a copy out.mp4

# حرق ترجمة عربية
ffmpeg -i in.mp4 -vf "subtitles=subs.srt:force_style='FontName=Arial,FontSize=18,Outline=2'" -c:a copy out_subs.mp4

# قص الصمت
auto-editor in.mp4 --edit audio:threshold=-30dB

# تجميع مقطعين
printf "file 'a.mp4'\nfile 'b.mp4'\n" > list.txt && ffmpeg -f concat -safe 0 -i list.txt -c copy joined.mp4
```

## ملاحظات

- الترجمة العربية على FFmpeg محتاجة خط عربي مثبّت على الجهاز، وإلا بتطلع مربعات. جرّب مقطع 5 ثواني الأول قبل التصدير الكامل.
- `-c copy` بيقص بسرعة من غير إعادة ترميز، بس لازم يكون في keyframe عند نقطة القص. لو القص مش مظبوط، شيل `-c copy`.
- FFmpeg ترخيصه LGPL افتراضيًا، وبينقل لـ GPL لو اتبنى بخيار `--enable-gpl` (زي نسخ winget و brew). إحنا بنشغّله كبرنامج منفصل، فمفيش أي التزام على قوالبنا.
- الترجمة العربية جوه ASS أظبط من `force_style`: ملف ASS بيمسك الخط والحدود والموضع، والحرق بيبقى `-vf "ass=voice.ass"`.
- الترجمة المترجمة بـ Argos بتراجع بالعين قبل الحرق؛ جودتها أقل من الموديلات الكبيرة، خصوصًا في العامية.
