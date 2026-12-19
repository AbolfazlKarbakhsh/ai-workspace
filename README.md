# AI Workspace

[فارسی](#fa) · [English](#en)

<a id="fa"></a>
<div dir="rtl">

## یک نقطهٔ شروع مشترک برای توسعه با هوش مصنوعی

وقتی روی یک پروژه با چند دستیار کدنویسی کار می‌کنید، معمولاً باید قواعد پروژه، دلیل تصمیم‌های قبلی و روش اجرای تست‌ها را دوباره توضیح دهید. این مخزن جایی برای نگه‌داشتن همین اطلاعات است تا جلسهٔ بعد بتوانید کار را از همان نقطه ادامه دهید.

می‌توانید از آن برای پیاده‌سازی یک قابلیت، رفع باگ، مرور کد یا تحویل کار به هم‌تیمی استفاده کنید. برای هر کار، دستیار از دستورالعمل‌های پروژه شروع می‌کند و فقط مهارت‌ها و اطلاعات مرتبط را می‌خواند. مثلاً برای رفع یک باگ، مسیر پیشنهادی این است که ابتدا رفتار را بازتولید کنید، یک اصلاح کوچک انجام دهید و با یک تست مرتبط مطمئن شوید که مشکل برنگشته است.

### از کجا شروع کنم؟

1. [راهنمای دستیارها](AGENTS.md) و [قواعد فضای کاری](.agents/WORKSPACE.md) را بخوانید.
2. برای هر پروژه‌ای که می‌خواهید ثبت کنید، [قالب معرفی پروژه](.agents/context/projects/PROJECT-TEMPLATE.md) را کپی کنید و مسیر فایل، روش اجرای تست‌ها و محدودیت‌های مهم را بنویسید.
3. برای کار پیش رو، از [گردش‌کارها](.agents/workflows/WORKFLOWS.md) و [مهارت‌ها](.agents/skills/) موارد مرتبط را انتخاب کنید. اگر کار به جلسهٔ دیگری منتقل می‌شود، [قالب تحویل کار](.agents/sessions/HANDOFF-TEMPLATE.md) کمک می‌کند آنچه انجام شده، نتیجهٔ تست‌ها و قدم بعدی را کوتاه ثبت کنید.

اطلاعات ورود، داده‌های مشتری و یادداشت‌های خصوصی پروژه را در فضای دسترسی‌محدود خودتان نگه دارید.

</div>

<a id="en"></a>

## A shared starting point for AI-assisted software development

When you work with more than one coding assistant, you often find yourself repeating the same project rules, explaining old decisions, and looking up how to run the tests. This repository gives those details a home so the next session can pick up where you left off.

Use it when building a feature, fixing a bug, reviewing a change, or handing work over to a teammate. The assistant starts with the project rules and reads the skills and context that fit the job. For a bug fix, for example, the workflow helps you reproduce the behavior, make a focused change, and check that the issue stays fixed.

### Getting started

1. Read the [agent guide](AGENTS.md) and the [workspace rules](.agents/WORKSPACE.md).
2. Copy the [project template](.agents/context/projects/PROJECT-TEMPLATE.md) for a project you want to track. Record where the code lives, how to run the tests, and what constraints matter.
3. Pick the relevant [workflow](.agents/workflows/WORKFLOWS.md) and [skills](.agents/skills/) for your task. If someone else will pick up the work, use the [handoff template](.agents/sessions/HANDOFF-TEMPLATE.md) to capture what changed, which checks passed, and what comes next.

Keep credentials, customer data, and private project notes in your own access-controlled workspace.
