البنية التحتية لصناعة المحتوى

مكتبة أدوات مجانية ومفتوحة المصدر بتغطي دورة صناعة المحتوى كاملة: من الفكرة، للسكريبت، للصوت، للصورة، للفيديو النهائي بالسبتايتل.


المستودع ده مش برنامج بيتشغل لوحده. هو دليل + قوالب: تعرف منه إيه الأدوات، وتاخد منه كود جاهز تبدأ بيه.


إزاي تستخدمه


اقرا الجزء اللي يخصك (سكريبت / صوت / صورة / فيديو).

ثبّت أداة واحدة بس، وجربها على ملف صغير.

لما تشتغل معاك، انزل على القوالب وخد القالب اللي بيوصّلها بخطوة تانية.


قاعدة واحدة: كل أداة هنا مجانية بالكامل. مفيش اشتراك، ومفيش "نسخة تجريبية بكارت بنك". الرخص المقبولة: MIT، Apache-2.0، GPL.



الأدوات: ١٧ أداة

Scripts — الفكرة والسكريبت

Ollama — MIT
https://github.com/ollama/ollama
بيشغّل موديل ذكاء اصطناعي على جهازك بأمر واحد، من غير حساب. بنستخدمه في العصف الذهني ومسودة السكريبت.


llama.cpp — MIT
https://github.com/ggml-org/llama.cpp
المحرّك اللي بيشغّل الموديلات على المعالج. Ollama مبني عليه. مش أول أداة تبدأ بيها.


Fabric — MIT
https://github.com/danielmiessler/Fabric
قوالب أوامر جاهزة (تلخيص، استخراج أفكار، كتابة سكريبت). بيشتغل مع Ollama.


Audio — الصوت

faster-whisper — MIT
https://github.com/SYSTRAN/faster-whisper
يحوّل الكلام لمكتوب بسرعة معقولة على المعالج، مع توقيت كل جملة. ده اللي بنستخدمه.


whisper — MIT
https://github.com/openai/whisper
النسخة الأصلية من OpenAI لنفس الشغل. أبطأ، لكن مرجع أساسي.


piper — GPL-3.0
https://github.com/OHF-Voice/piper1-gpl
يحوّل النص لصوت على جهازك، من غير إنترنت. فيه ٣ أصوات عربية: ar_JO-kareem-low، ar_JO-kareem-medium، ar_JO-clartts-medium.


noisereduce — MIT
https://github.com/timsainb/noisereduce
يشيل الضوضاء الخلفية من التسجيل بالكود.


Audacity — GPL-3.0
https://github.com/audacity/audacity
برنامج تحرير صوت كامل. للمراجعة والقص بإيدك.


Visuals — الصور

ComfyUI — GPL-3.0
https://github.com/Comfy-Org/ComfyUI
توليد صور بالذكاء الاصطناعي بواجهة سحب ووصل.


diffusers — Apache-2.0
https://github.com/huggingface/diffusers
توليد صور بالكود جوه بايثون، من غير واجهة.


rembg — MIT
https://github.com/danielgatis/rembg
يشيل خلفية الصورة ويخليها شفافة.


Pillow — MIT-CMU
https://github.com/python-pillow/Pillow
معالجة الصور: قص، تصغير، تحويل صيغة، كتابة نص.


Video_Automation — المونتاج والسبتايتل

FFmpeg — LGPL-2.1+ (بعض البيلدات GPL)
https://github.com/FFmpeg/FFmpeg
العمّال اللي بيعمل كل حاجة في الفيديو والصوت من سطر أوامر. كل أداة تانية بتنادي عليه.


MoviePy — MIT
https://github.com/Zulko/moviepy
تركيب فيديو بكود بايثون: مقاطع وصوت ونص وترتيبهم.


OpenTimelineIO — Apache-2.0
https://github.com/AcademySoftwareFoundation/OpenTimelineIO
صيغة موحّدة لتوقيتات المقاطع، لما المشروع يكبر ويبقى فيه أكتر من برنامج.


LosslessCut — GPL-2.0
https://github.com/mifi/lossless-cut
تقطيع ودمج فيديو بدون إعادة معالجة: في ثواني وبدون فقدان جودة.


Subtitle Edit — MIT
https://github.com/SubtitleEdit/subtitleedit
برنامج تحرير سبتايتل: تصحيح النصوص والتوقيتات.



القوالب: ٧ قوالب جاهزة

كل قالب بيعمل خطوة واحدة كويس. مفيش قالب بيعمل فيديو كامل لوحده.


1) هيكل سكريبت من موضوع

محتاج: Ollama شغّال على جهازك + موديل متحمّل (ollama pull llama3.2). مفيش مفتاح API.


import json, sys, urllib.request

MODEL = "llama3.2"
PROMPT = """أنت كاتب سكريبت فيديو. اكتب هيكل سكريبت قصير عن: {topic}
الشكل: مقدمة في سطرين، ٤ نقاط (عنوان + جملة شرح)، خاتمة في سطرين.
بالعربي البسيط، ومن غير مقدمات."""

topic = sys.argv[1] if len(sys.argv) > 1 else "توفير الكهرباء في البيت"
body = json.dumps({"model": MODEL, "prompt": PROMPT.format(topic=topic), "stream": False}).encode()
req = urllib.request.Request("http://localhost:11434/api/generate", data=body,
                             headers={"Content-Type": "application/json"})
print(json.load(urllib.request.urlopen(req, timeout=600))["response"].strip())

2) صوت أو فيديو ← ملف سبتايتل

محتاج: pip install faster-whisper. بيشتغل على المعالج، ومش محتاج كارت شاشة.


import sys
from faster_whisper import WhisperModel

def t(sec):
    ms = int(round(sec * 1000)); h, ms = divmod(ms, 3600000); m, ms = divmod(ms, 60000)
    s, ms = divmod(ms, 1000)
    return f"{h:02d}:{m:02d}:{s:02d},{ms:03d}"

src = sys.argv[1]                      # voice.mp3 أو video.mp4
model = WhisperModel("small", device="cpu", compute_type="int8")
segments, info = model.transcribe(src, language="ar")   # سيبه None للاكتشاف التلقائي

with open("out.srt", "w", encoding="utf-8") as fh:
    for i, seg in enumerate(segments, 1):
        fh.write(f"{i}\n{t(seg.start)} --> {t(seg.end)}\n{seg.text.strip()}\n\n")
print("خلص: out.srt — راجعه بإيدك قبل ما تحرقه")

3) حرق السبتايتل على الفيديو

محتاج: FFmpeg بس.


ffmpeg -y -i video.mp4 -vf "subtitles=ar.srt:force_style='FontSize=20'" -c:a copy out.mp4

لازم يكون على الجهاز خط عربي مثبّت (زي fonts-noto-naskh-arabic) عشان الحروف تظهر متصلة. اتجرّب وطلع سليم.


4) مقاطع أفقية ← فيديو رأسي ٩:١٦

محتاج: pip install "moviepy>=2.0" + FFmpeg مثبّت.


import sys
from moviepy import VideoFileClip, concatenate_videoclips

W, H = 1080, 1920
pieces = []
for path in sys.argv[1:]:
    clip = VideoFileClip(path)
    w, h = clip.size
    tw = int(h * W / H)                       # نقص من النص عشان نملأ الرأسي
    if tw <= w:
        x1 = (w - tw) // 2
        clip = clip.cropped(x1=x1, y1=0, x2=x1 + tw, y2=h)
    else:
        th = int(w * H / W); y1 = (h - th) // 2
        clip = clip.cropped(x1=0, y1=y1, x2=w, y2=y1 + th)
    pieces.append(clip.resized((W, H)))

concatenate_videoclips(pieces, method="compose").write_videofile(
    "vertical.mp4", codec="libx264", audio_codec="aac", fps=30)

المقاطع بتتقص من النص، فأي حاجة على جنب الشاشة الأصلية ممكن تتقص.


5) إزالة خلفية كل الصور في فولدر

محتاج: pip install "rembg[cli]". أول تشغيل بينزّل موديل (~١٧٠ ميجا) مرة واحدة.


rembg p images/ images_png/

6) تنظيف صوت

محتاج: FFmpeg بس.


ffmpeg -y -i raw.wav -af "highpass=f=80,afftdn=nr=12:nf=-30,loudnorm=I=-16:TP=-1.5:LRA=11" -ar 48000 clean.wav

loudnorm=I=-16 هو مستوى الصوت المناسب لليوتيوب.


7) تعليق صوتي عربي من ملف نصي

محتاج: برنامج piper + ملف صوت .onnx تنزّلهم بنفسك من مستودع piper. مش بيتثبتوا من هنا.


piper -m ar_JO-kareem-medium.onnx -f voiceover.wav < script.txt


خطة المجلدات لما تنتقل للكمبيوتر

الملف ده لوحده بيوصّل الفكرة، لكن الشغل الحقيقي في مجلدات. لما يبقى معاك كمبيوتر، قسّم المستودع كده:


Content-Creation-Infrastructure/
├── README.md                  ← الملف ده (دليل + ملخص)
├── Scripts/README.md          ← شرح أدوات الفكرة والسكريبت
├── Audio/README.md            ← شرح أدوات الصوت
├── Visuals/README.md          ← شرح أدوات الصور
├── Video_Automation/README.md ← شرح أدوات المونتاج والسبتايتل
├── workflows/
│   ├── README.md              ← ترتيب القوالب وإيه اللي كل واحد محتاجه
│   ├── requirements.txt       ← الأدوات اللي بتتثبت بـ pip
│   ├── 01_script_outline.py
│   ├── 02_transcribe_to_srt.py
│   ├── 03_burn_subtitles.sh
│   ├── 04_vertical_from_clips.py
│   ├── 05_remove_background.sh
│   ├── 06_clean_audio.sh
│   └── 07_tts_piper.sh
└── .gitignore                 ← يمنع رفع المخرجات والمفاتيح

كل قالب من السبعة يتحول لملف باسمه في workflows/، والكود هو نفسه اللي فوق. مفيش حاجة بتضيع لما تبدأ بملف واحد.


اللي مش موجود (بصراحة)


مفيش زرار واحد بيعمل فيديو كامل. كل أداة شغّالة لوحدها، والقوالب بتوصل خطوتين أو تلاتة.

توليد الصور محتاج جهاز معقول. من غير كارت شاشة بيمشي على المعالج لكن بطيء.

جودة الصوت العربي في piper مقبولة مش مثالية.

المونتاج هنا برمجي: أنت بتحدد إيه يحصل فين. مفيش مونتاج ذكي يفهم المحتوى لوحده.


أمان

المستودع ده مفيهوش أي مفتاح API ولا كلمة سر ولا بيانات شخصية، وده مقصود. لو حبيت تضيف أدوات محتاجة مفاتيح بعدين، حط المفاتيح في ملف .env متجاهَل، مش في المستودع.

