# فهرس الأدوات

كل أداة هنا موجودة فعلًا، وترخيصها مقروء من صفحة المستودع نفسها، ومفيش فيها حاجة مدفوعة.
آخر تحقق: **22 ديسمبر 2026**.

الرموز: 🟢 ترخيص متساهل (MIT / Apache / BSD / Unlicense) — 🟡 GPL (مجاني بالكامل، لكن لو عدّلت كوده ووزّعته لازم تشارك تعديلك بنفس الترخيص).

---

## 1. Scripts — الفكرة والسكريبت

### 🟢 Ollama — تشغيل موديلات ذكاء اصطناعي على جهازك
- المستودع: https://github.com/ollama/ollama — MIT
- بيعمل إيه: بينزّل ويشغّل موديلات مفتوحة على جهازك بأمر واحد. الأفكار، العناوين، صياغة السكريبت.
- تثبيت: من https://ollama.com/download (ويندوز/ماك/لينكس)
- أول أمر: `ollama run qwen2.5:7b`
- ملاحظة: الأداة MIT، لكن كل موديل ليه ترخيصه. الموديلات المفتوحة فعلًا زي Qwen2.5 (Apache-2.0) أأمن اختيار.

### 🟢 llama.cpp — نفس الفكرة بدون Docker وبسرعة أعلى
- المستودع: https://github.com/ggml-org/llama.cpp — MIT
- بيعمل إيه: بيشغّل ملفات `.gguf` على المعالج العادي، من غير كارت شاشة قوي.
- تثبيت: `brew install llama.cpp` (ماك) أو اتبع صفحة المستودع
- أول أمر: `llama-cli -m model.gguf -p "اكتب فكرة فيديو عن قصة مصرية"`

### 🟢 Trafilatura — استخراج نص نضيف من صفحة ويب
- المستودع: https://github.com/adbar/trafilatura — Apache-2.0
- بيعمل إيه: بياخد رابط صفحة ويرجّع النص الأساسي بدون قوائم وإعلانات. للبحث وتجميع المصادر.
- تثبيت: `pip install trafilatura`
- أول أمر: `trafilatura -u "https://example.com/article" -o source.txt`

### 🟢 MarkItDown — تحويل الملفات لنص قابل للقراءة
- المستودع: https://github.com/microsoft/markitdown — MIT
- بيعمل إيه: PDF أو Word أو PowerPoint → Markdown. لما المصدر كتاب أو تقرير.
- تثبيت: `pip install 'markitdown[all]'`
- أول أمر: `markitdown report.pdf -o report.md`

### 🟢 CAMeL Tools — أدوات اللغة العربية
- المستودع: https://github.com/CAMeL-Lab/camel_tools — MIT
- بيعمل إيه: مجموعة أدوات للعربية: تطبيع النص، تشكيل بالحركات، تحليل صرفي، وتحديد اللهجة. بتفيد قبل التعليق الصوتي (الكلمة المشكولة بتتنطق صح) وقبل البحث (نص موحّد بيرجّع نتايج أنضف).
- تثبيت: `pip install camel-tools` ثم `camel_data -i light`
- أول أمر: `camel_diac -o script_mashkoul.txt script.txt`
- ملاحظة: قاعدة البيانات بتاخد مساحة في أول تحميل. التشكيل مضبوط على الفصحى؛ العامية المصرية بيطلع فيها أخطاء، فالمشكول بيتشاف بالعين قبل ما يتحوّل لصوت.

### 🟢 DDGS — بحث ويب من غير مفتاح
- المستودع: https://github.com/deedy5/ddgs — MIT
- بيعمل إيه: بحث ويب بيرجّع عنوان ورابط ومقتطف. بيكمّل Trafilatura: الأول تلاقي الرابط، وبعدين تسحب النص الكامل.
- تثبيت: `pip install -U ddgs`
- أول أمر: `python -c "from ddgs import DDGS; [print(r['href']) for r in DDGS().text('أسعار الكهرباء في مصر', max_results=5)]"`
- ملاحظة: بيسحب نتايج من محركات بحث، فممكن يتوقف لو محرك غيّر واجهته. النتيجة رابط مش مصدر — المصدر هو الصفحة اللي هتتفتح.

---

## 2. Audio — التفريغ والصوت

### 🟡 edge-tts — صوت مصري حقيقي (سحابي، مجاني، بدون مفتاح)
- المستودع: https://github.com/rany2/edge-tts — LGPL-3.0 (وملف الـ SRT لوحده MIT)
- بيعمل إيه: بيستخدم خدمة القراءة الصوتية بتاعة متصفح Edge، وفيها صوتين مصريين: `ar-EG-SalmaNeural` (بنت) و `ar-EG-ShakirNeural` (ولد). الجودة أعلى بكتير من Piper، وبيطلع SRT مع الصوت في نفس الأمر.
- تثبيت: `pip install edge-tts`
- أول أمر: `edge-tts --voice ar-EG-SalmaNeural --text "النهاردة هنتكلم عن حاجة تانية خالص" --write-media draft.mp3 --write-subtitles draft.srt`
- حدود لازم تعرفها: الصوت مش مفتوح المصدر — جاي من سيرفر مايكروسوفت. محتاج إنترنت، وممكن يتقفل أو يتغيّر من غير إشعار، والاستخدام الآلي مش مصرّح بيه صريح في شروطهم. ده الاستثناء الوحيد للسحابة في المستودع، ومكتوب عشان تعرف المخاطرة مش عشان تنساها. للمسودة والاختبار السريع؛ الصوت النهائي لسه صوتك.

### 🟢 Whisper — تحويل الكلام لنص
- المستودع: https://github.com/openai/whisper — MIT
- بيعمل إيه: تفريغ صوتي بأكثر من 90 لغة، منها العربية، وبيرجّع SRT جاهز.
- تثبيت: `pip install -U openai-whisper` (محتاج FFmpeg)
- أول أمر: `whisper voice.mp3 --language ar --model medium --output_format srt`
- ملاحظة: `medium` توازن كويس بين الدقة والسرعة. `large-v3` أدق وأبطأ.

### 🟢 whisper.cpp — نفس Whisper بدون Python
- المستودع: https://github.com/ggml-org/whisper.cpp — MIT
- بيعمل إيه: نسخة C++ سريعة على المعالج، مناسبة للأجهزة الضعيفة وللتشغيل دفعة واحدة.
- تثبيت: من صفحة المستودع (بناء أو نسخة جاهزة)
- أول أمر: `whisper-cli -m models/ggml-medium.bin -l ar -f voice.wav`

### 🟢 faster-whisper — أسرع Whisper للشغل بالجملة
- المستودع: https://github.com/SYSTRAN/faster-whisper — MIT
- بيعمل إيه: نفس النتيجة بسرعة أعلى وذاكرة أقل، وبيعمل timestamps.
- تثبيت: `pip install faster-whisper`
- أول أمر:
 `python -c "from faster_whisper import WhisperModel; m=WhisperModel('medium'); print(' '.join(s.text for s in m.transcribe('voice.mp3', language='ar')[0]))"`

### 🟢 WhisperX — توقيت كل كلمة على حدة
- المستودع: https://github.com/m-bain/whisperX — BSD-2-Clause
- بيعمل إيه: تفريغ بتوقيت دقيق للكلمة، وده اللي بيخلّي الترجمة تظهر في اللحظة الصح.
- تثبيت: `pip install whisperx`
- أول أمر: `whisperx voice.mp3 --language ar --output_format srt`

### 🟡 Piper — تعليق صوتي محلي
- المستودع: https://github.com/OHF-Voice/piper1-gpl — GPL-3.0
- بيعمل إيه: تحويل نص لصوت بشري على الجهاز، سريع وبدون إنترنت.
- أصوات عربية متاحة: `ar_JO-kareem` و `ar_JO-clartts` (لهجة أردنية، مش مصرية) من https://huggingface.co/rhasspy/piper-voices
- تثبيت: `pip install piper-tts`
- أول أمر: `echo "أهلاً بيك" | piper -m ar_JO-kareem-medium.onnx -f out.wav`

### 🟡 eSpeak NG — صوت احتياطي لكل اللغات
- المستودع: https://github.com/espeak-ng/espeak-ng — GPL-3.0
- بيعمل إيه: تحويل نص لصوت في 100+ لغة. صوته آلي، لكنه موجود دايمًا وبيشتغل في أي مكان.
- تثبيت: `sudo apt install espeak-ng` أو `brew install espeak-ng`
- أول أمر: `espeak-ng -v ar -w out.wav "أهلاً بيك"`

### 🟢 DeepFilterNet — تنظيف الصوت من الضوضاء
- المستودع: https://github.com/Rikorose/DeepFilterNet — MIT أو Apache-2.0 (اختيارك)
- بيعمل إيه: بيشيل دوشة المكان من تسجيل صوتك ويسيب الصوت واضح.
- تثبيت: `pip install deepfilternet`
- أول أمر: `deepFilter noisy.wav`

### 🟡 Pedalboard — سلسلة معالجة صوت
- المستودع: https://github.com/spotify/pedalboard — GPL-3.0
- بيعمل إيه: فلتر ترددات واطية، كومبريسور، EQ، وليمتر — على المعالج وبسرعة. بدل ما تخمّن أرقام فلاتر FFmpeg، بتكتب سلسلة الصوت بالكود وتسمع الفرق.
- تثبيت: `pip install pedalboard`
- أول أمر:
```
python -c "
from pedalboard import Pedalboard, HighpassFilter, Compressor, Limiter
from pedalboard.io import AudioFile
with AudioFile('voice.wav') as f:
    audio, sr = f.read(f.frames), f.samplerate
board = Pedalboard([HighpassFilter(80), Compressor(threshold_db=-18, ratio=3), Limiter(threshold_db=-1)])
with AudioFile('voice_clean.wav', 'w', sr, audio.shape[0]) as out:
    out.write(board(audio, sr))
"
```
- ملاحظة: ده بيظبط الصوت مش بيصلّحه. لو التسجيل فيه دوشة، DeepFilterNet الأول وبعده Pedalboard.

---

## 3. Visuals — الصور

### 🟢 Pillow — معالجة الصور بالكود
- المستودع: https://github.com/python-pillow/Pillow — MIT-CMU (HPND)
- بيعمل إيه: قص، تحجيم، كتابة نص على الصورة، وتجهيز الصورة المصغّرة بمقاساتها.
- تثبيت: `pip install pillow`
- أول أمر: `python -c "from PIL import Image; Image.open('in.jpg').resize((1080,1920)).save('out.jpg')"`

### 🟢 arabic-reshaper + python-bidi — نص عربي مظبوط في Pillow
- المستودعات: https://github.com/mpcabd/python-arabic-reshaper — MIT | https://github.com/MeirKriheli/python-bidi — LGPL-3.0
- بيعمل إيه: Pillow بيرسم الحروف العربي منفصلة ومقلوبة لو النسخة اللي عندك مش مبنية بـ libraqm. الاتنين دول بيوصّلوا الحروف ويظبطوا الاتجاه قبل الرسم، فالعنوان يطلع مقروء بدل حروف مقطّعة.
- تثبيت: `pip install arabic-reshaper python-bidi`
- أول أمر:
```
python -c "
import arabic_reshaper
from bidi.algorithm import get_display
from PIL import Image, ImageDraw, ImageFont
img = Image.new('RGB', (1080, 400), 'black')
d = ImageDraw.Draw(img)
f = ImageFont.truetype('Cairo-Bold.ttf', 110)
d.text((60, 100), get_display(arabic_reshaper.reshape('العنوان هنا')), font=f, fill='white')
img.save('title.png')
"
```
- ملاحظة: لو Pillow عندك مبني بـ Raqm، جرّب الأول `d.text(..., direction='rtl')` — لو الحروف طلعت مظبوطة مش محتاج الاتنين دول.

### 🟢 rembg — إزالة الخلفية
- المستودع: https://github.com/danielgatis/rembg — MIT
- بيعمل إيه: بيشيل خلفية الصورة ويسيب العنصر لوحده بخلفية شفافة.
- تثبيت: `pip install rembg`
- أول أمر: `rembg i in.jpg out.png`

### 🟢 Real-ESRGAN — تكبير الصور بجودة
- المستودع: https://github.com/xinntao/Real-ESRGAN — BSD-3-Clause
- بيعمل إيه: بيكبّر صورة صغيرة 4 أضعاف من غير ما تبوظ. للصور القديمة والمصغّرات.
- تثبيت: `git clone https://github.com/xinntao/Real-ESRGAN && pip install -r Real-ESRGAN/requirements.txt`
- أول أمر: `python inference_realesrgan.py -n RealESRGAN_x4plus -i in.jpg`

### 🟢 Diffusers — توليد الصور بالكود
- المستودع: https://github.com/huggingface/diffusers — Apache-2.0
- بيعمل إيه: مكتبة بايثون لتوليد وتعديل الصور بموديلات مفتوحة.
- تثبيت: `pip install diffusers transformers accelerate torch`
- ملاحظة: الأداة Apache-2.0، لكن كل موديل ليه ترخيصه. راجع ترخيص الموديل قبل الاستخدام التجاري.

### 🟡 ComfyUI — واجهة توليد صور بالسحب والإفلات
- المستودع: https://github.com/Comfy-Org/ComfyUI — GPL-3.0
- بيعمل إيه: بناء مسار توليد صور بصريًا بدل الكود، وتشغيله محليًا.
- تثبيت: `git clone https://github.com/Comfy-Org/ComfyUI && pip install -r ComfyUI/requirements.txt`
- أول أمر: `python ComfyUI/main.py` ثم افتح `http://127.0.0.1:8188`

### 🟢 stable-diffusion.cpp — توليد صور على المعالج
- المستودع: https://github.com/leejet/stable-diffusion.cpp — MIT
- بيعمل إيه: بيشغّل موديلات SD و Flux و Wan على CPU من غير كارت شاشة ومن غير خدمة سحابية، وفيه تحويل صورة لفيديو (image-to-video) بنفس الموديلات.
- تثبيت: نسخة جاهزة من صفحة المستودع أو بناء بـ cmake
- أول أمر: `sd -m sd-v1-5.safetensors -p "شارع مصري بالليل" -o out.png`
- ملاحظة: **غير مجرّب عندنا**. على CPU الصورة الواحدة بتاخد دقايق، والفيديو أضعاف كده. متسجّل هنا لأنه الطريق الوحيد لتوليد صور محلي من غير كارت، مش لأنه جاهز للشغل اليومي.

### 🟢 Manim — موشن جرافيك بالكود
- المستودع: https://github.com/ManimCommunity/manim — MIT
- بيعمل إيه: رسوم متحركة بالكود: أشكال، أرقام، خطوط زمنية، وانتقالات. للشورتات اللي فيها شرح أو مقارنة أرقام بدل صور ثابتة.
- تثبيت: `pip install manim` (محتاج FFmpeg)
- أول أمر: `manim -ql scene.py MyScene`
- ملاحظة: النص العربي جوه Manim ليه نفس مشكلة Pillow (تشكيل واتجاه). الحل العملي: تحضّر النص كصورة PNG من Visuals وتستوردها في المشهد بدل ما تكتبه جوه الرسم.

---

## 4. Video_Automation — المونتاج والترجمة

### 🟡 FFmpeg — المحرك الأساسي للصوت والفيديو
- المستودع: https://github.com/FFmpeg/FFmpeg — LGPL-2.1+ (وبيبقى GPL-2.0+ لو اتبنى بخيار `--enable-gpl`)
- بيعمل إيه: قص، دمج، تحويل صيغ، حرق ترجمة، تصدير رأسي 1080×1920. أي حاجة صوتية أو مرئية بتعديل.
- تثبيت: `winget install Gyan.FFmpeg` أو `brew install ffmpeg` أو `sudo apt install ffmpeg`
- أول أمر: `ffmpeg -i in.mp4 -vf scale=1080:1920 -c:a copy out.mp4`

### 🟢 MoviePy — مونتاج ببايثون
- المستودع: https://github.com/Zulko/moviepy — MIT
- بيعمل إيه: تركيب المقاطع والنصوص والصوت بكود بايثون، لما FFmpeg لوحده يبقى معقّد.
- تثبيت: `pip install moviepy`
- أول أمر: `python -c "from moviepy import VideoFileClip; VideoFileClip('in.mp4').subclipped(0,10).write_videofile('out.mp4')"`

### 🟢 yt-dlp — تحميل فيديوهاتك
- المستودع: https://github.com/yt-dlp/yt-dlp — Unlicense
- بيعمل إيه: تنزيل فيديو أو صوت من رابط. **لمحتواك أو محتوى مصرّح بيه بس.**
- تثبيت: `pip install -U yt-dlp`
- أول أمر: `yt-dlp -f "bv*+ba" "URL"`

### 🟢 auto-editor — قص الصمت تلقائيًا
- المستودع: https://github.com/WyattBlue/auto-editor — Unlicense
- بيعمل إيه: بيشيل السكتات والوقفات الطويلة من التسجيل، فالفيديو يبقى أسرع وأشد.
- تثبيت: `pip install auto-editor`
- أول أمر: `auto-editor input.mp4 --edit audio:threshold=-30dB`

### 🟢 PySceneDetect — تقسيم الفيديو لمشاهد
- المستودع: https://github.com/Breakthrough/PySceneDetect — BSD-3-Clause
- بيعمل إيه: بيكشف القطعات بين المشاهد ويقسّم الفيديو لملفات، أو بيطلّع قائمة بالتوقيتات. للطويل→شورت: بتشوف اللقطات المتاحة قبل ما تختار منها بدل ما تلف الفيديو كله.
- تثبيت: `pip install scenedetect` (محتاج FFmpeg)
- أول أمر: `scenedetect -i long.mp4 detect-adaptive list-scenes split-video`

### 🟢 pysubs2 — تعديل ملفات الترجمة
- المستودع: https://github.com/tkarabela/pysubs2 — MIT
- بيعمل إيه: SRT ↔ ASS، وتغيير الخط والحجم والحدود والموضع، وإعادة التوقيت. ملف ASS بيدّي تحكم في الترجمة العربية أدق من `force_style` في FFmpeg.
- تثبيت: `pip install pysubs2`
- أول أمر:
```
python -c "
import pysubs2
subs = pysubs2.load('voice.srt')
st = subs.styles['Default']
st.fontname, st.fontsize, st.outline, st.borderstyle = 'Cairo', 64, 4, 1
subs.save('voice.ass')
"
```
- ملاحظة: بعد كده الحرق بـ `ffmpeg -i video.mp4 -vf "ass=voice.ass" -c:a copy out.mp4`.

### 🟢 Argos Translate — ترجمة بدون إنترنت
- المستودع: https://github.com/argosopentech/argos-translate — MIT
- بيعمل إيه: ترجمة offline على CPU بين العربي والإنجليزي وغيرهما. للنسخة المترجمة من الترجمة، أو لترجمة مصدر أجنبي قبل ما تكتب السكريبت.
- تثبيت: `pip install argostranslate`
- أول أمر: `argospm update && argospm install translate-ar_en && argos-translate --from-lang ar --to-lang en "الكلام اللي عايز تترجمه"`
- ملاحظة: لو اسم الحزمة مختلف، `argospm search ar` بيوريك المتاح. الجودة أقل من الموديلات الكبيرة وبتتوه في العامية، فبتراجع بالعين قبل الحرق.

---

## اللي مش موجود هنا وليه

- **أدوات مدفوعة أو بخدمة سحابية**: مستبعدة بقاعدة المستودع.
- **موديلات صوت عربي تجاري**: موديلات زي XTTS و Fish Speech أوزانها بترخيص غير تجاري، أو محتاجة اشتراك. عشان كده الصوت العربي هنا إما Piper أو eSpeak NG أو صوتك انت.
- **أدوات بتخترق شروط منصات**: مستبعدة. أي أداة بتخالف شروط خدمة منصة بتعرّض الحساب للخطر.

### مشاريع اتراجعت واترفضت (22 ديسمبر 2026)

كل واحد فيهم اتفتح على صفحة مستودعه، واتقرأ ترخيصه وآخر تعديل فيه:

- **Wav2Lip** (حركة شفايف): مفيش ملف ترخيص خالص، والاستخدام بحثي بس. مرفوض.
- **SadTalker** (كلام على صورة): آخر تعديل أكتوبر 2023، ومحتاج كارت شاشة. مرفوض.
- **MuseTalk** و **LatentSync** (حركة شفايف): الترخيص MIT و Apache-2.0، بس بيحتاجوا CUDA. مؤجلين لحد ما يبقى فيه كارت شاشة.
- **demucs** (فصل الغنا عن الموسيقى): المستودع متوقف (archived) من أبريل 2024. مرفوض.
- **stable-ts** (توقيت ترجمة): المستودع متوقف من مايو 2026. WhisperX بيعمل نفس الشغل ولسه شغّال.
- **ShortGPT** (شورتات أوتوماتيك): آخر تعديل فبراير 2025، ومحتاج مفاتيح خدمات مدفوعة في الأساس. مرفوض.
- **MoneyPrinterTurbo** (خط إنتاج شورت كامل): MIT وشغّال، وبيشتغل من غير مفاتيح لو استخدمت Ollama وملفاتك المحلية. بس مبني على مشاهد ستوك مش صور ثابتة متحركة، فمش بديل لخطنا، ومسجّل هنا كمرجع للتركيب بس.
- **RIFE** (فريمات بين الفريمات): آخر تعديل سبتمبر 2025. مرفوض على قاعدة السنة.
- **sherpa-onnx**: وقت تشغيل واحد للتفريغ والصوت والتقسيم، بس بيكرّر whisper.cpp و Piper، والزيادة الوحيدة عنده فصل المتكلمين — مش محتاجينها في قناة بصوت واحد.
- **ffmpeg-normalize**: FFmpeg نفسه فيه `loudnorm`، فالقوالب بتستخدمه مباشرة بدل أداة زيادة.
- **ffsubsync**: بيفيد بس لو ملف الترجمة جاي من بره. ترجمتنا بتتولد من نفس الصوت، فالتوقيت مظبوط أصلاً.
- **Motion Canvas** (موشن بالكود): MIT، بس نفس شغل Manim ومحتاج Node ومتصفح للتصدير. Manim أقرب لخطنا.
- **Kokoro** (صوت): Apache-2.0 وجودته عالية، بس مفيش فيه صوت عربي. مرفوض.
- **F5-TTS / Fish Speech / XTTS**: أوزانهم غير تجارية. مرفوض، وده مذكور فوق أصلاً.
