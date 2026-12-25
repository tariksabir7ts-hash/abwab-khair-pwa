# متتبع أبواب الخير (PWA)

تطبيق ويب تقدمي (PWA) يعمل على **iPhone** و **iPad** وجميع الأجهزة **بدون إنترنت (Offline)** مع الميزات التالية:

- **نظام الثمار المتعددة (Combo)**: العمل الواحد يفعّل لك عدة أبواب (36 باب و 41 عمل).
- **عداد يومي (Streak)** + **هدف يومي قابل للتعديل**.
- **تصفير يومي تلقائي** عند منتصف الليل (حسب التوقيت المحلي) مع حفظ كل يوم في **سجل الأيام وخريطة الالتزام (آخر 30 يوماً)**.
- **مزامنة تلقائية مجانية بين الآيفون والآيباد** عبر Supabase (اختيارية — التطبيق يعمل 100% بدونها).
- **نسخ احتياطي كامل (Export / Import JSON)** متوافق مع النسخة القديمة v1 والجديدة v2.
- **نشر تلقائي عبر GitHub Pages** باستخدام ملف `.github/workflows/pages.yml`.

## التثبيت على iPhone و iPad
1. افتح رابط التطبيق في **Safari**.
2. اضغط على زر المشاركة **Share**.
3. اختر **Add to Home Screen / إضافة إلى الشاشة الرئيسية**.

## إعداد المزامنة السحابية المجانية (اختياري)
1. أنشئ مشروعاً مجانياً على https://supabase.com.
2. من **SQL Editor** نفّذ هذا الكود:

```sql
create table if not exists public.abwab_sync (
  sync_code text primary key,
  payload jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);

alter table public.abwab_sync enable row level security;

create policy "abwab_sync_read" on public.abwab_sync
  for select using (true);
create policy "abwab_sync_insert" on public.abwab_sync
  for insert with check (true);
create policy "abwab_sync_update" on public.abwab_sync
  for update using (true) with check (true);
```

3. من **Settings → API** انسخ **Project URL** و **anon public key**.
4. داخل التطبيق اضغط على **☁️ المزامنة والنسخ** وأدخل الرابط والمفتاح و**كود مزامنة طويل وسرّي** موحد في الآيفون والآيباد.
