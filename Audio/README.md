# Audio — التفريغ والتعليق الصوتي

دور المجلد: تحويل الصوت لنص بتوقيت، وتنضيف الصوت، وتوليد تعليق صوتي.

## الأدوات

| الأداة | الترخيص | دورها |
| --- | --- | --- |
| [Whisper](https://github.com/openai/whisper) | MIT | تفريغ صوتي عربي وإخراج SRT |
| [faster-whisper](https://github.com/SYSTRAN/faster-whisper) | MIT | نفس التفريغ أسرع وبذاكرة أقل |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | MIT | تفريغ من غير Python |
| [WhisperX](https://github.com/m-bain/whisperX) | BSD-2-Clause | توقيت لكل كلمة، ضروري للترجمة الدقيقة |
| [Piper](https://github.com/OHF-Voice/piper1-gpl) | GPL-3.0 | تعليق صوتي محلي |
| [eSpeak NG](https://github.com/espeak-ng/espeak-ng) | GPL-3.0 | صوت احتياطي لكل اللغات |
| [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) | MIT / Apache-2.0 | إزالة ضوضاء المكان |

## إزاي بنستخدمها

1. الصوت الخام بيتنضّف بـ DeepFilterNet.
2. التفريغ بـ Whisper أو faster-whisper لو عايزين سرعة.
3. التوقيت الدقيق بـ WhisperX لما الترجمة هتتحرق على الفيديو.
4. الصوت النهائي: صوتك انت، أو Piper لو محتاجين مسودة سريعة.

## أوامر جاهزة

```bash
# تنظيف الصوت
deepFilter raw_voice.wav

# تفريغ عربي مع SRT
whisper raw_voice.wav --language ar --model medium --output_format srt

# توقيت لكل كلمة
whisperx raw_voice.wav --language ar --output_format srt

# صوت محلي
echo "أهلاً بيك في عالم الحكايات" | piper -m ar_JO-kareem-medium.onnx -f intro.wav
```

## حدود لازم تعرفها

- **الصوت العربي المفتوح محدود.** Piper فيه صوت أردني (`ar_JO-kareem`) مش مصري، وجودته مقبولة للمسودة بس. eSpeak NG صوته آلي. الموديلات العربية الأعلى جودة أوزانها بترخيص غير تجاري أو محتاجة اشتراك، فمش موجودة هنا.
- القرار العملي: التعليق النهائي بصوتك، والأدوات دي للمسودات والتفريغ والترجمة.
- التفريغ العربي بيغلط في الأسماء والكلمات العامية. راجع الـ SRT قبل الحرق، خصوصًا أسماء الأعلام.
