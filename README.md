# مختبر محمود للتدقيق وأدوات بايثون | Mahmood Audit Lab

- **Telegram Channel:** https://t.me/mahmood_audit_lab
- **Contact:** https://t.me/Mahmoud1444a

## الخدمات | Services
- **فحص مستودعات Git ضد تسريب الأسرار وتحصين بوابة الرفع (`pre-push` + `GitHub Actions`)** بوضع قراءة فقط أوفلاين وتقارير `Markdown / HTML / JSON` موثّقة ببصمة `SHA-256`.
- **تدقيق جودة كود بايثون ما قبل الإطلاق (Pre-Launch QA)** مع تقرير موثّق ببصمة `SHA-256`.
- **فحص جودة النصوص والتوثيق العربي** (`UNBALANCED_CODE_FENCE` وأخطاء التنسيق).
- **أدوات CLI خفيفة بـ Python القياسي (`stdlib`)** تعمل حتى على الأجهزة محدودة الموارد بدون إنترنت.

> **ملاحظة شفافة:** خدمات الفحص هي مراجعة جودة وجاهزية ما قبل الإطلاق وليست شهادات أمن سيبراني رسمية. لا يُفحص أي مشروع إلا بإذن صاحبه.

## Benchmark: Native-ARM `llama-server` on Android / Termux
Running Llama 3.2 3B Instruct (`Q4_K_M`, `1.87 GiB`) on `7.2 GiB` RAM / Qualcomm Adreno 619:

| Metric | Old prebuilt (`llama-cpp-1.1.1-4`) | Native-ARM build (Clang 21.1.8, `-t 4`) |
| --- | --- | --- |
| Total latency | `53,998.42 ms` | `1,845.32 ms` (**~29× faster**) |
| Prompt eval | `13,839.22 ms` | `554.82 ms` (`7.21 tok/s`) |
| Token eval | `40,159.20 ms` (`0.10 tok/s`) | `1,290.50 ms` (`3.87–5.58 tok/s`) |

**Key notes:**
- Build flags: `-DLLAMA_CURL=OFF -DLLAMA_OPENSSL=OFF -j1` (avoids OpenSSL 4.1.1 error and Android `signal 9` OOM kills).
- Adreno 619 Vulkan lacks `16-bit storage` (`fp16: 0`), so CPU-native `-ngl 0` is used.
- Low-RAM flags for multitasking: `--no-repack --cache-ram 0 --no-warmup`.

## نموذج تقرير حقيقي | Sample Audit Report
يمكنك الاطلاع على مثال فعلي لشكل التقرير الذي يتسلّمه العميل (مبني على `audit_sample_demo` وفحص `mos check --lang ar`):
- [`sample_audit_report.json`](./sample_audit_report.json)
