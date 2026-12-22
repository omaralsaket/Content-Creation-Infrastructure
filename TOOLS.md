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

---

## 2. Audio — التفريغ والصوت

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

---

## 3. Visuals — الصور

### 🟢 Pillow — معالجة الصور بالكود
- المستودع: https://github.com/python-pillow/Pillow — MIT-CMU (HPND)
- بيعمل إيه: قص، تحجيم، كتابة نص على الصورة، وتجهيز الصورة المصغّرة بمقاساتها.
- تثبيت: `pip install pillow`
- أول أمر: `python -c "from PIL import Image; Image.open('in.jpg').resize((1080,1920)).save('out.jpg')"`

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

---

## اللي مش موجود هنا وليه

- **أدوات مدفوعة أو بخدمة سحابية**: مستبعدة بقاعدة المستودع.
- **موديلات صوت عربي تجاري**: موديلات زي XTTS و Fish Speech أوزانها بترخيص غير تجاري، أو محتاجة اشتراك. عشان كده الصوت العربي هنا إما Piper أو eSpeak NG أو صوتك انت.
- **أدوات بتخترق شروط منصات**: مستبعدة. أي أداة بتخالف شروط خدمة منصة بتعرّض الحساب للخطر.
