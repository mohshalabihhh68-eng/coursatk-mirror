# Coursatk Mirror v2 – Metadata + On-Demand Stream

منصة مرآة لـ **coursatk.online**  
بتسحب الكتالوج أوتوماتيك (سنين / مواد / مدرسين / محاضرات)  
ولما الطالب يطلب فيديو → بتجيب له رابط تشغيل فريش من سيرفرهم (**مفيش تحميل**).

## إزاي بيشتغل

1. **Scheduler** كل 30 دقيقة بيمشي على الـ API ويحدث قاعدة البيانات (Metadata فقط).
2. الفرونت بيعرض السنوات → المواد → المدرسين → المحاضرات من الـ API بتاعك.
3. لما الطالب يدوس Play:
   - الفرونت يستدعي `GET /api/videos/{id}/stream`
   - السيرفر يجيب `stream_url` + `token` من stream-weave
   - الفرونت يشغّل الـ HLS (hls.js)

## التثبيت والتشغيل

```bash
cd coursatk_mirror
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## الـ API

كل الطلبات محتاجة:
```
X-Api-Key: coursatk-mirror-secret-change-me
```

| Method | Path | وصف |
|--------|------|-----|
| GET | `/api/years` | السنين |
| GET | `/api/years/{id}/subjects` | المواد |
| GET | `/api/subjects/{id}/teachers` | المدرسين |
| GET | `/api/teachers/{id}/chapters` | الشapters |
| GET | `/api/chapters/{id}/lectures` | المحاضرات |
| GET | `/api/lectures/{id}/content` | قائمة فيديوهات + PDFs |
| GET | `/api/videos/{id}/stream` | **رابط تشغيل فريش** |
| GET | `/api/sync/status` | حالة السينك |
| POST | `/api/sync/trigger` | سينك يدوي |

### مثال تشغيل فيديو (Frontend)

```js
const res = await fetch(`/api/videos/${videoId}/stream`, {
  headers: { "X-Api-Key": "coursatk-mirror-secret-change-me" }
});
const { stream_url, token } = await res.json();

const hls = new Hls({
  xhrSetup: (xhr) => {
    xhr.setRequestHeader("Authorization", `Bearer ${token}`);
  }
});
hls.loadSource(stream_url);
hls.attachMedia(videoElement);
```

## ملاحظات

- مفيش تحميل فيديوهات ولا PDFs على سيرفرك.
- التوكن بيتجدد أوتوماتيك.
- الباك إند خفيف جدًا (ينفع على VPS صغير أو حتى Railway).
- الفرونت على Vercel.
