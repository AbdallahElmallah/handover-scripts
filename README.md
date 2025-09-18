# Handover: Ops Scripts & Services

Document purpose: Quick reference guide providing an Overview + How-To for all Operations-related services and scripts. All commands are documented in GitHub README style.
---

## 1) compare-incidents-service
- Location: folder `compareAndCollectIncidents` (فيها `docker-compose.yml`).
- Path: /home/ubuntu/compareAndCollectIncidents/
- Purpose: Docker service بتعمل listen على Postgres (event table) وتشوف الـ incidents اللي حالتها Active/In-Progress، وتقارنها مع Camunda بالـ `event_id`.
- **Results Table**: `issues_and_complains_system.compare_incidents` - بيحفظ فيه نتائج المقارنة مع `incident_date` (وقت تحديث حالة المعاملة من Active إلى Finished)
- Logic:
  - لو موجودة في Camunda → تمام.
  - لو مش موجودة في Camunda → بيتم `UPDATE status_id = 3` في `event` table عشان تُعتبر Finished وتختفي من الـ Map.
- Run/Stop:
  ```bash
  docker-compose up -d   # start in background من داخل فولدر الخدمة
  docker-compose down    # إيقاف يدوي عند الحاجة
  ```
- Notes:
  - `restart: always` موجود في compose → لو الكونتينر اتمسح بالغلط بيرجع تلقائيًا.

---

## 2) DifferencesScript
- Location: `DifferencesScript` (فيها `docker-compose.yml`).
- Path: /home/ubuntu/DifferencesScript/
- Purpose: مقارنة بين DB و Camunda:
  - يعرض incidents الموجودة في DB ومش في Camunda والعكس.
  - يطلع الـ incidents اللي `assigned_to` فاضي أو `network_id` فاضي.
- Run:
  ```bash
  docker-compose up      # هتشوف counts وlists في اللوج
  ```
- Output Example: Shows totals for matches/mismatches + empty fields, and ends with `exited with code 0` when complete.

---

## 3) system_alert (Cron Hourly)
- Purpose: Python script بيراقب CPU/RAM/Storage و Patroni. لو أي threshold اتحقق → يبعث Email لـ Support Team.
- Cron: `sudo crontab -e` → مجدول كل ساعة.
- Config Path: `/home/ubuntu/system_alert/utils/script_utils.py`
- Thresholds داخل `class SystemUtils`:
  ```python
  RAM_THRESHOLD_PERCENTAGE = 85
  STORAGE_THRESHOLD_PERCENTAGE = 95
  PATRONI_THRESHOLD_IN_MB = 0
  CPU_THRESHOLD_PERCENTAGE = 90
  ```
- Edit Flow:
  1) عدّل القيم في الملف أعلاه.
  2) احفظ فقط. (مفيش restart؛ الـ cron هيشغل السكربت كل ساعة بالقيم الجديدة).

- **إيقاف مؤقت للـ Cron Jobs**:
  ```bash
  sudo crontab -e    # ادخل باسورد الـ machine
  ```
  ضع `#` قبل السطر ده لإيقافه مؤقتاً:
  ```bash
  # 0 * * * * cd /home/ubuntu/system_alert && /usr/bin/python3 main.py
  ```
  لإعادة التشغيل: امسح الـ `#` واحفظ.

- **تغيير إعدادات البريد الإلكتروني**:
  - Path: `/home/ubuntu/system_alert/monitor_scripts/send_zoho_email.py`
    ```python
    mail_group_email = "support.team@penta-b.com"  # غيّر الإيميل هنا
    ```

---

## 4) submit_notify (Machine 40) – Cron كل 5 دقايق

- **Server**: Machine 40
- **Location**: `/home/ubuntu/submit_notify/`
- Structure: Folder باسم `submit_notify` + log file.
- **Purpose**: سكربت بيعمل `curl` عشان يخلي المعاملات اللي بتعلق في "every two hours workflow" تمشي تاني
- Schedule: شغال بـ cron كل 5 دقائق.

### إيقاف مؤقت للـ Cron Job
لو عايز توقف الـ script مؤقتاً:
```bash
sudo crontab -e
# علق السطر بإضافة # في البداية:
# */05 * * * * /home/ubuntu/submit_notify/submit_notify.sh
```
ولإعادة تشغيله، شيل الـ `#` من بداية السطر.

---

## 5) cleanup break table (Cron كل 10 دقايق)
- Purpose: تنظيف الـ Map من الكسور/مناطق الإصلاحات اللي مالهاش معاملات مرتبطة:
  - لو مفيش record في `event` table → يحذف من جدول الـ break/maintenance .
  - لو موجودة بس حالة الـ event منتهية → يحدّث حالة الكسر/الإصلاح إلى Finished برضه.
- Schedule: مجدول via cron كل 10 دقائق.
- Path: /home/ubuntu/cleanup-break-table/

- **إيقاف مؤقت**:
  ```bash
  sudo crontab -e    # ادخل باسورد الـ machine
  ```
  ضع `#` قبل السطر ده لإيقافه مؤقتاً:
  ```bash
  # */10 * * * * cd /home/ubuntu/cleanup-break-table && /usr/bin/python3 cleanup_break_table.py
  ```

---

## 6) event_handler
- Files: يحتوي `data.json` + `event_handler.py`.
- Path: /home/ubuntu/event_handler/
- Purpose: بتحط فيه Object من Kafka topic `pbpmCreateProcess`.
- Flow:
  1) بناءً على `event_id` بيتم إنشاء DB record.
  2) فيه DB trigger على `add_date` بياخد الوقت الحالي وقت الإنشاء.
  3) بعد الإنشاء، السكربت بيحدّث `add_date` بتاريخ الموجود داخل `data.json` عشان يعكس التاريخ الأصلي للمعاملة.
- Usage: يستخدم مع docker-compose up ويتعامل مع Kafka topic objects مباشرة.

---

## 7) event_query
- Path: `/home/ubuntu/event_query/script/query_event.py`
- Base Path: /home/ubuntu/event_query/
- Edit:
  ```python
  # List of event_ids
  EVENT_IDS = [
      254183
  ]
  ```
  - اكتب الـ `event_id`s اللي عايز تجيب الـ data object ليها (للاستخدام في Kafka produce مثلًا).
- Run:
  ```bash
  docker-compose up               # أو
  docker-compose build && docker-compose up
  # لو ظهر error:
  docker-compose down && docker-compose build && docker-compose up
  ```

---

## 8) filter_docker_logs
- Path: `/home/ubuntu/filter_docker_logs/`
- Run:
  ```bash
  docker-compose up
  ```
  - اتبع الـ prompts لاختيار الـ service والفترة الزمنية.
  - هتتخزن اللوجز في: `/home/ubuntu/filter_docker_logs/logs/` باسم الخدمة + المدة.

---
