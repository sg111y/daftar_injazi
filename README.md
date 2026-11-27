# دفتر إنجازي

تطبيق عربي متجاوب لمتابعة المهام والإنجاز اليومي والتقويم والإحصائيات والتقرير السنوي.

## التشغيل
افتح `index.html` في المتصفح أو ارفع محتويات المجلد إلى GitHub Pages.

## ما يعمل مباشرة
- إضافة المهام وتعديلها وحذفها وتفعيلها/إيقافها.
- مهام يومية أو أيام الأسبوع أو مرة واحدة.
- تسجيل إنجاز كل يوم وملاحظاته.
- تقويم شهري وإحصائيات وتقرير سنوي.
- طباعة التقرير إلى PDF من نافذة الطباعة.
- تصدير CSV يفتح في Excel، ونسخة احتياطية JSON واستيرادها.
- حفظ محلي في المتصفح.

## تفعيل المزامنة السحابية (Supabase)
المزامنة السحابية اختيارية وتحتاج مشروع Supabase مجانيًا. أنشئ مشروعًا في Supabase ثم افتح SQL Editor ونفّذ:

```sql
create table if not exists public.user_data (
  user_id uuid primary key references auth.users(id) on delete cascade,
  data jsonb not null default '{"tasks":[],"logs":{},"notes":{}}'::jsonb,
  updated_at timestamptz not null default now()
);

alter table public.user_data enable row level security;

create policy "Users can read their own data"
on public.user_data for select
using (auth.uid() = user_id);

create policy "Users can insert their own data"
on public.user_data for insert
with check (auth.uid() = user_id);

create policy "Users can update their own data"
on public.user_data for update
using (auth.uid() = user_id)
with check (auth.uid() = user_id);
```

بعد ذلك:
1. من Supabase > Project Settings > API انسخ Project URL والمفتاح العام `anon` أو `publishable` (لا تستخدم `service_role` مطلقًا).
2. ارفع التطبيق إلى استضافة HTTPS مثل GitHub Pages.
3. افتح التطبيق > الإعدادات، وأدخل الرابط والمفتاح والبريد وكلمة المرور.
4. أنشئ حسابًا، ثم أكّد البريد إن طلب Supabase ذلك، وبعدها سجّل الدخول.
5. اضغط «مزامنة الآن». على الجهاز الثاني أدخل إعدادات المشروع نفسها وسجّل الدخول بالحساب ذاته ثم اضغط مزامنة.

### تنبيه مهم
- بيانات Supabase محمية بسياسات RLS أعلاه بحيث يرى كل مستخدم بياناته فقط.
- المزامنة في هذه النسخة يدوية عبر زر «مزامنة الآن» وبعد التعديلات تحاول الصفحة المزامنة تلقائيًا عند الاتصال.
- عند الانتقال بين الأجهزة لأول مرة، سجّل الدخول في الجهاز الجديد ثم استخدم المزامنة. احتفظ بنسخة JSON احتياطية قبل استيراد بيانات جديدة.
- لا تضع مفتاح `service_role` داخل صفحة الويب؛ المفتاح العام فقط هو المناسب للمتصفح.
