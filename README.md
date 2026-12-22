# استوديو فكّ بثّ هوية المسيّرات Remote ID | Drone Remote ID Broadcast Decoder Studio

**المبرمج مرتضى / Programmer Mortada**

🔗 المعاينة / Preview: https://murtaza-omr.github.io/drone-remote-id-decoder/

## العربية

أداة حقيقية لفكّ رسائل **ASTM F3411 / Open Drone ID** (25 بايت لكل رسالة) التي تبثّها المسيّرات عبر Bluetooth/Wi‑Fi: الهوية الأساسية، الموقع/الاتجاه/السرعة، المصادقة، الهوية الذاتية، النظام وموقع المشغّل، هوية المشغّل، وحزم الرسائل (نوع 0xF) — حتى المضمّنة داخل لقطة hex أطول، مع كشف OUI الواي‑فاي `FA:0B:BC` و`50:6F:9A`.

- **لوحة تحكم البثّ المفكوك**: رسائل مفكوكة، هويات فريدة، إصلاحات موقع، الحالة، أقصى ارتفاع/سرعة، مسافة المشغّل (Haversine)، تنبيهات، واكتمال الأنواع.
- **رسوم من بياناتك**: توزيع الأنواع، مسار ارتفاع/سرعة، خريطة مواضع بلا بلاطات خارجية، وبوصلة اتجاه.
- **فحص اكتمال بثّ** محسوب — ليس شهادة قانونية. توقيع المصادقة يُعرض hex فقط دون ادعاء تحقق.
- **بصراحة**: الصفحة لا تستقبل راديو/Wi‑Fi/Bluetooth بنفسها؛ الصق لقطة من مستقبِل أو Wireshark أو تطبيق OpenDroneID. أداة فكّ وتحليل فقط — لا مُرمِّز/مُرسِل عمداً.
- العيّنة داخل الصفحة **اصطناعية للتجربة فقط** ومُعلَّمة بوضوح، ليست لقطة حقيقية.
- ثنائي اللغة عربي RTL / إنجليزي LTR، مساعد «صابونة AI» يجيب عن بياناتك محلياً ولا تُرسل أسئلة البيانات أبداً؛ الأسئلة العامة فقط تُرسل إلى خدمة صابونة. فكّ البثّ واللقطة يبقيان محلياً في المتصفح. تصدير JSON/CSV ونسخ ملخص.

### طريقة الاستخدام
1. افتح رابط المعاينة.
2. الصق hex (مسافات/نقطتان/`0x`/أسطر جديدة) أو base64، أو ارفع ملف `.txt`/`.hex`/`.bin`.
3. اضغط «فكّ البثّ» واقرأ اللوحة والخرائط وبطاقات الرسائل حقلًا بحقل مع التنبيهات.
4. أو اضغط «عيّنة اصطناعية للتجربة فقط» لتجربة فورية.
5. صدّر JSON/CSV أو انسخ الملخص، واسأل صابونة AI عن بياناتك.

## English

A real decoder for **ASTM F3411 / Open Drone ID** messages (25 bytes each) broadcast by drones over Bluetooth/Wi‑Fi: Basic ID, Location/Vector, Authentication, Self-ID, System/operator position, Operator ID, and Message Packs (type 0xF) — including packs embedded in a longer hex capture, with Wi‑Fi OUI detection (`FA:0B:BC`, `50:6F:9A`).

- **Decoded-broadcast dashboard**: messages decoded, unique IDs, location fixes, status, max altitude/speed, operator distance (haversine), warnings, type completeness.
- **Charts from your data**: type distribution, altitude/speed track, tile-free position plot, heading compass.
- **Broadcast completeness check**, computed — not legal certification. Authentication signatures are shown as hex only, never claimed verified.
- **Honestly**: the page cannot receive radio/Wi‑Fi/Bluetooth itself; paste a capture from a receiver, Wireshark, or an OpenDroneID app. Decoder/analyzer only — deliberately no encoder/transmitter.
- The in-page sample is **synthetic, for trying only**, clearly labeled — never a real capture.
- Bilingual Arabic RTL / English LTR, Sabouna AI assistant answering from your data locally — data questions are never sent; only general questions go to the Sabouna service. Decoding and your capture stay local in your browser. JSON/CSV export and copy-summary.

### How to use
1. Open the preview link.
2. Paste hex (spaces/colons/`0x`/newlines) or base64, or upload a `.txt`/`.hex`/`.bin` file.
3. Press **Decode broadcast** and read the dashboard, charts and field-by-field message cards with warnings.
4. Or press **Synthetic sample (try only)** for an instant try.
5. Export JSON/CSV or copy the summary, and ask Sabouna AI about your data.

## التواصل / Contact

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732)
- Phone: [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
