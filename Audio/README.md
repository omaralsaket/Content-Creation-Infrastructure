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
| [edge-tts](https://github.com/rany2/edge-tts) | LGPL-3.0 | صوت مصري حقيقي للمسودة (سحابي، بدون مفتاح) |
| [Pedalboard](https://github.com/spotify/pedalboard) | GPL-3.0 | سلسلة معالجة الصوت: فلتر، كومبريسور، ليمتر |

## إزاي بنستخدمها

1. الصوت الخام بيتنضّف بـ DeepFilterNet.
2. التفريغ بـ Whisper أو faster-whisper لو عايزين سرعة.
3. التوقيت الدقيق بـ WhisperX لما الترجمة هتتحرق على الفيديو.
4. المسودة السريعة قبل التسجيل: edge-tts بصوت مصري، أو Piper لو مفيش إنترنت. الصوت النهائي صوتك انت.
5. بعد التنضيف: Pedalboard بيسدّ الفلتر الواطي ويظبط المستوى، وبعدها التسليم.

## أوامر جاهزة

```bash
# تنظيف الصوت
deepFilter raw_voice.wav

# تفريغ عربي مع SRT
whisper raw_voice.wav --language ar --model medium --output_format srt

# توقيت لكل كلمة
whisperx raw_voice.wav --language ar --output_format srt

# مسودة بصوت مصري
edge-tts --voice ar-EG-SalmaNeural --text "$(cat script.md)" --write-media draft.mp3 --write-subtitles draft.srt

# صوت محلي
echo "أهلاً بيك في عالم الحكايات" | piper -m ar_JO-kareem-medium.onnx -f intro.wav
```

## حدود لازم تعرفها

- **الصوت المفتوح المصدر بالمصري لسه مش موجود.** Piper فيه صوت أردني (`ar_JO-kareem`) مش مصري، وجودته للمسودة بس. eSpeak NG صوته آلي. الموديلات الأعلى جودة (XTTS و Fish Speech و F5-TTS) أوزانها بترخيص غير تجاري.
- **الاستثناء الوحيد: edge-tts.** بياخد صوتين مصريين حقيقيين (`ar-EG-SalmaNeural` و `ar-EG-ShakirNeural`) من خدمة مايكروسوفت، مجانًا وبدون مفتاح. بس هو سحابي ومش مفتوح المصدر، وممكن يتقفل في أي وقت. للمسودة والاختبار، مش للصوت النهائي.
- القرار العملي: التعليق النهائي بصوتك، وedge-tts للمسودة السريعة قبل التسجيل، والتفريغ والترجمة على الأدوات المحلية.
- التفريغ العربي بيغلط في الأسماء والكلمات العامية. راجع الـ SRT قبل الحرق، خصوصًا أسماء الأعلام.
