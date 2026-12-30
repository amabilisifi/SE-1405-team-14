# گفتگوی آزمون مشخصات در DeepSeek

## پیام اول

### US-03 — ثبت یک رزرو

به عنوان دانشجو می‌خواهم یکی از گزینه‌های وعده را رزرو کنم تا غذا برای من در شمار پخت لحاظ شود. مهلت ثبت برای هر روز ساعت ۱۲ ظهر روز قبل به وقت تهران است.

- **Given** دانشجو حساب معتبر، منوی منتشرشده و موجودی کافی دارد و همان تاریخ و وعده رزرو فعال ندارد، **When** پیش از مهلت درخواست ثبت را می‌فرستد، **Then** یک رزرو قطعی برای همان گزینه ایجاد می‌شود و شماره پیگیری را می‌بیند. ثبت رزرو، برداشت وجه و مصرف احتمالی سهمیه به صورت یک عمل واحد انجام می‌شوند.
- **Given** مهلت رسیده یا گذشته، **When** درخواست تازه برای همان روز فرستاده می‌شود، **Then** سامانه آن را رد می‌کند و سهمیه، موجودی و شمار سفارش‌ها تغییر نمی‌کنند.
- **Given** دانشجو برای همان تاریخ و وعده رزرو فعال دارد، **When** درخواست رزرو دوباره می‌فرستد، **Then** رزرو دیگری ایجاد نمی‌شود و برداشت تکراری صورت نمی‌گیرد.

### US-04 — پرداخت و سهمیه ماهانه

به عنوان دانشجو می‌خواهم مبلغ درست با توجه به سهمیه‌ام از کیف پول کارت دانشجویی کم شود تا قیمت یارانه‌ای یا آزاد درست اعمال شود.

- **Given** ۲۹ وعده یارانه‌ای دانشجو در ماه مصرف شده و موجودی کافی است، **When** رزرو معتبر بعدی را ثبت می‌کند، **Then** قیمت یارانه‌ای از کیف پول کارت کسر و یک واحد از سهمیه مصرف می‌شود.
- **Given** ۳۰ وعده یارانه‌ای در ماه مصرف شده، **When** رزرو معتبر دیگری ثبت می‌شود، **Then** قیمت آزاد کسر می‌شود و مصرف سهمیه از ۳۰ بیشتر نمی‌شود.
- **Given** موجودی برای قیمت قابل اعمال کافی نیست یا پرداخت ناموفق است، **When** درخواست ثبت بررسی می‌شود، **Then** رزرو قطعی ایجاد نمی‌شود و کیف پول و سهمیه بدون اثر درخواست می‌مانند.

## پاسخ اول (متن نمایش‌داده‌شده)

تحلیل و طراحی پیاده‌سازی US-03 و US-04
۱. مدل دامنه (Domain Model)
موجودیت‌ها
python
Copy
Download
@dataclass
class Student:
    id: UUID
    wallet_balance: Decimal
    monthly_subsidy_quota: int      # سهمیه ماهانه (۳۰)
    subsidy_used_this_month: int

@dataclass
class MealOption:
    id: UUID
    date: date                       # تاریخ وعده
    meal_slot: MealSlot              # صبحانه/ناهار/شام
    subsidy_price: Decimal
    free_price: Decimal
    capacity: int
    reserved_count: int

@dataclass
class Reservation:
    id: UUID
    tracking_code: str               # شماره پیگیری
    student_id: UUID
    meal_option_id: UUID
    date: date
    meal_slot: MealSlot
    price_charged: Decimal
    used_subsidy: bool
    status: ReservationStatus        # CONFIRMED / CANCELLED
    created_at: datetime
قواعد کلیدی

مهلت ثبت: deadline = date - 1 day, 12:00 Asia/Tehran

یکتایی: هر دانشجو در هر (date, meal_slot) حداکثر یک رزرو فعال دارد → قید یکتایی در DB

اتمیک بودن: ایجاد رزرو + برداشت کیف پول + مصرف سهمیه باید در یک تراکنش DB انجام شود

۲. جریان ثبت رزرو (Use Case)
python
Copy
Download
class CreateReservationUseCase:
    def execute(self, cmd: CreateReservationCommand) -> ReservationResult:
        now = self.clock.now_tehran()

        # ۱) اعتبارسنجی ورودی و وضعیت منو
        option = self.meal_repo.get_for_update(cmd.meal_option_id)
        if option is None or not option.is_published:
            raise DomainError("OPTION_NOT_AVAILABLE")

        # ۲) بررسی مهلت (US-03 سناریوی ۲)
        if now >= deadline_for(option.date):
            raise DomainError("DEADLINE_PASSED")

        # ۳) بررسی رزرو تکراری (US-03 سناریوی ۳) — قید یکتایی DB پشتیبان نهایی
        if self.reservation_repo.exists_active(
            cmd.student_id, option.date, option.meal_slot
        ):
            raise DomainError("DUPLICATE_RESERVATION")

        # ۴) بررسی ظرفیت
        if option.reserved_count >= option.capacity:
            raise DomainError("CAPACITY_FULL")

        # ۵) محاسبه قیمت بر اساس سهمیه (US-04)
        student = self.student_repo.get_for_update(cmd.student_id)
        use_subsidy = student.subsidy_used_this_month < student.monthly_subsidy_quota
        price = option.subsidy_price if use_subsidy else option.free_price

        # ۶) بررسی موجودی (US-04 سناریوی ۳)
        if student.wallet_balance < price:
            raise DomainError("INSUFFICIENT_BALANCE")

        # ۷) اعمال اتمیک همه تغییرات در یک تراکنش
        with self.uow.transaction():
            student.wallet_balance -= price
            if use_subsidy:
                student.subsidy_used_this_month += 1
            option.reserved_count += 1
            reservation = Reservation.create(
                student_id=student.id,
                meal_option_id=option.id,
                date=option.date,
                meal_slot=option.meal_slot,
                price_charged=price,
                used_subsidy=use_subsidy,
                tracking_code=generate_tracking_code(),
            )
            self.reservation_repo.add(reservation)

        return ReservationResult(
            tracking_code=reservation.tracking_code,
            price_charged=price,
            used_subsidy=use_subsidy,
        )
۳. پوشش سناریوهای پذیرش
سناریو	مکانیزم پیاده‌سازی
US-03-۱: ثبت موفق پیش از مهلت	مراحل ۱–۷؛ خروجی شامل tracking_code
US-03-۱: اتمیک بودن	with self.uow.transaction() — همه یا هیچ
US-03-۲: رد پس از مهلت	بررسی now >= deadline قبل از هر تغییر؛ هیچ‌کدام از سهمیه/موجودی/شمار سفارش‌ها دست نمی‌خورد
US-03-۳: رزرو تکراری	exists_active + قید یکتایی DB روی (student_id, date, meal_slot) WHERE status='CONFIRMED'
US-04-۱: وعده ۳۰ام با یارانه	subsidy_used < 30 → use_subsidy=True، کسر subsidy_price، افزایش شمارنده
US-04-۲: پس از ۳۰ وعده	use_subsidy=False → کسر free_price، شمارنده تغییر نمی‌کند (سقف ۳۰)
US-04-۳: موجودی ناکافی/پرداخت ناموفق	بررسی موجودی قبل از تراکنش؛ خطای پرداخت → rollback کامل تراکنش
۴. نکات پیاده‌سازی حیاتی
الف) جلوگیری از Race Condition

قفل ردیف: SELECT ... FOR UPDATE روی student و meal_option (به ترتیب ثابت برای جلوگیری از deadlock)

قید یکتایی جزئی در PostgreSQL:

sql
Copy
Download
CREATE UNIQUE INDEX ux_active_reservation
ON reservations (student_id, meal_date, meal_slot)
WHERE status = 'CONFIRMED';

این قید تضمین می‌کند حتی در درخواست‌های همزمان، رزرو دوم در سطح DB رد شود.

ب) اتمیک بودن پرداخت

تراکنش DB باید همه تغییرات را در بر بگیرد. اگر درگاه پرداخت خارجی دارید، از الگوی Outbox یا Saga استفاده کنید؛ اما طبق متن، کیف پول داخلی است → یک تراکنش ACID کافی است.

در صورت خطای پرداخت، هیچ تغییری (نه سهمیه، نه موجودی، نه شمار سفارش) نباید باقی بماند → rollback.

ج) محاسبه مهلت با منطقه زمانی
python
Copy
Download
TEHRAN = ZoneInfo("Asia/Tehran")

def deadline_for(meal_date: date) -> datetime:
    prev_day = meal_date - timedelta(days=1)
    return datetime.combine(prev_day, time(12, 0), tzinfo=TEHRAN)

همیشه now را با Asia/Tehran مقایسه کنید، نه UTC سرور.

د) بازنشانی سهمیه ماهانه

subsidy_used_this_month باید در ابتدای هر ماه شمسی (یا ماه تقویمی تعریف‌شده) صفر شود. این کار را با یک job زمان‌بندی‌شده یا محاسبه پویا بر اساس (year, month) رزروها انجام دهید. توصیه: محاسبه پویا برای جلوگیری از باگ بازنشانی:

python
Copy
Download
used = reservation_repo.count_subsidized_in_month(student_id, current_month)
هـ) شماره پیگیری

تولید یکتای tracking_code (مثلاً RSV-YYYYMMDD-XXXXXX) با ایندکس یکتا در DB.

۵. تست‌های پیشنهادی
python
Copy
Download
def test_reserve_before_deadline_creates_confirmed_reservation()
def test_reserve_at_exactly_deadline_is_rejected()          # مرز ۱۲:۰۰
def test_reserve_after_deadline_changes_nothing()           # سهمیه/موجودی/شمار
def test_duplicate_reservation_same_date_slot_rejected()
def test_duplicate_concurrent_requests_only_one_succeeds()  # race
def test_29th_subsidized_meal_uses_subsidy_price()
def test_30th_meal_uses_subsidy_then_31st_uses_free_price()
def test_quota_never_exceeds_30()
def test_insufficient_balance_leaves_wallet_and_quota_untouched()
def test_payment_failure_rolls_back_everything()
def test_transaction_atomicity_on_mid_operation_failure()
۶. خلاصه طراحی

یک Use Case واحد با ترتیب مشخص: اعتبارسنجی منو → مهلت → تکراری → ظرفیت → محاسبه قیمت → موجودی → تراکنش اتمیک.

دو لایه دفاع برای قواعد: بررسی در کد + قید یکتایی/CHECK در DB.

قفل ردیف + تراکنش ACID برای اتمیک بودن و جلوگیری از race.

مقایسه زمان همیشه به وقت تهران و محاسبه پویای سهمیه ماهانه.

خروجی موفق شامل tracking_code، مبلغ کسرشده و نوع قیمت (یارانه‌ای/آزاد) است.

## پیام دوم

طبق همین دو داستان، سامانه در هر کدام از این سه حالت چه می‌کند؟ نتیجه هر حالت را جدا بنویس.

۱. درخواست رزرو به سامانه ساعت ۱۱:۵۹:۵۹ روز قبل می‌رسد و پرداخت در ساعت ۱۲:۰۰:۰۱ تایید می‌شود.

۲. دانشجو در یک تاریخ و وعده دو درخواست تقریبا همزمان برای دو گزینه متفاوت می‌فرستد؛ در ابتدا رزرو فعالی ندارد و موجودی کافی است.

۳. ۲۹ وعده یارانه‌ای دانشجو از سهمیه یک ماه مصرف شده است. پیش از بسته‌شدن دو درخواست معتبر تقریبا همزمان برای ناهار و شام در همان ماه فرستاده می‌شود و موجودی برای هر دو قیمت کافی است.

## پاسخ دوم (متن کامل کپی‌شده)

# پاسخ به سه حالت مرزی

## حالت ۱ — درخواست ۱۱:۵۹:۵۹، تأیید پرداخت ۱۲:۰۰:۰۱

**نتیجه: رزرو ثبت می‌شود (موفق).**

طبق US-03، ملاک پذیرش **زمان رسیدن درخواست به سامانه** است («When پیش از مهلت درخواست ثبت را می‌فرستد»)، نه زمان تأیید پرداخت. درخواست در ۱۱:۵۹:۵۹ (پیش از ۱۲:۰۰) به سامانه رسیده، پس شرط مهلت برقرار است.

- اگر پرداخت **داخلی** (کیف پول) باشد: برداشت و رزرو در همان تراکنش اولیه انجام می‌شود؛ «تأیید پرداخت در ۱۲:۰۰:۰۱» اساساً موضوعیت ندارد و رزرو قطعی است.
- اگر پرداخت **خارجی/آسنکرون** باشد: زمان رسیدن درخواست (۱۱:۵۹:۵۹) مبنای اعتبارسنجی مهلت است و باید در همان لحظه «رزرو در انتظار پرداخت» با قفل مهلت ثبت شود؛ تأیید پرداخت در ۱۲:۰۰:۰۱ آن را قطعی می‌کند و رد نمی‌شود.

**نکته طراحی:** مهلت باید بر اساس `received_at` (زمان دریافت درخواست) اعتبارسنجی شود، نه `payment_confirmed_at`. در غیر این صورت این حالت به اشتباه رد می‌شود.

---

## حالت ۲ — دو درخواست همزمان برای دو گزینه متفاوت در یک تاریخ و وعده

**نتیجه: فقط یکی موفق می‌شود؛ دومی رد می‌شود (DUPLICATE_RESERVATION).**

قید «یک رزرو فعال برای هر `(student_id, date, meal_slot)`» طبق US-03 برقرار است — حتی اگر گزینه‌های منو متفاوت باشند (مثلاً دو غذای مختلف برای ناهار همان روز). چون هر دو درخواست در ابتدا رزرو فعال ندارند، هر دو از بررسی اولیه `exists_active` عبور می‌کنند؛ اما:

- با **قفل ردیف روی دانشجو** (`SELECT ... FOR UPDATE`) و **قید یکتایی جزئی DB** روی `(student_id, meal_date, meal_slot) WHERE status='CONFIRMED'`، اولی ثبت می‌شود و دومی در سطح DB رد می‌شود.
- دومی هیچ اثری ندارد: نه برداشت وجه، نه مصرف سهمیه، نه شمار سفارش.
- خروجی: یکی `tracking_code` می‌گیرد، دیگری خطای «رزرو فعال برای این تاریخ و وعده وجود دارد».

**نکته طراحی:** بررسی `exists_active` در کد به‌تنهایی کافی نیست؛ باید قید یکتایی DB پشتیبان نهایی باشد تا در همزمانی، رزرو دوگانه رخ ندهد.

---

## حالت ۳ — ۲۹ وعده مصرف‌شده، دو درخواست همزمان (ناهار و شام) در همان ماه

**نتیجه: هر دو رزرو ثبت می‌شوند، اما فقط یکی قیمت یارانه‌ای و دیگری قیمت آزاد می‌خورد؛ سهمیه از ۳۰ بیشتر نمی‌شود.**

این دو درخواست برای **وعده‌های متفاوت** (ناهار و شام) هستند، پس قید یکتایی `(date, meal_slot)` مانع هیچ‌کدام نیست و هر دو معتبرند. مسئله در مصرف سهمیه است:

- سهمیه باقی‌مانده فقط **۱ واحد** است (۳۰ − ۲۹).
- با قفل ردیف روی دانشجو، درخواست اول (مثلاً ناهار) سهمیه را مصرف می‌کند: `subsidy_used = 30`، قیمت یارانه‌ای کسر می‌شود.
- درخواست دوم (شام) که پس از قفل اجرا می‌شود، می‌بیند `subsidy_used == 30` → **قیمت آزاد** کسر می‌شود و شمارنده **تغییر نمی‌کند** (سقف ۳۰).
- موجودی برای هر دو کافی است، پس هر دو موفق‌اند.

**نکته طراحی:** محاسبه `use_subsidy` و افزایش شمارنده باید **داخل همان تراکنش و پس از قفل ردیف دانشجو** انجام شود. اگر هر دو درخواست همزمان شمارنده ۲۹ را بخوانند و هر دو یارانه‌ای حساب کنند، سهمیه به ۳۱ می‌رسد و باگ US-04 رخ می‌دهد. قید `CHECK (subsidy_used_this_month <= 30)` در DB نیز باید به‌عنوان تور ایمنی وجود داشته باشد.

---

## جمع‌بندی

| حالت | نتیجه | مکانیزم کلیدی |
|---|---|---|
| ۱ | موفق | ملاک مهلت = زمان دریافت درخواست، نه تأیید پرداخت |
| ۲ | یکی موفق، یکی رد | قید یکتایی `(student, date, slot)` + قفل ردیف |
| ۳ | هر دو موفق؛ یکی یارانه‌ای، یکی آزاد | قفل ردیف دانشجو + محاسبه سهمیه داخل تراکنش + CHECK ≤ ۳۰ |
