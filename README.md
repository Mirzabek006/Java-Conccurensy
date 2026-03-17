# Java-Conccurensy
ThreadandThreadUnsefandImmutableandmuttable
Java Concurrency
Java Concurrency
Java’da Concurrency (parallel ishlash) — bu bir dastur ichida
bir nechta vazifalarni (tasks) bir vaqtning o‘zida bajarish
imkoniyati. Bu ko‘pincha multithreading dasturlarni yaratish bilan
bog‘liq bo‘lib, zamonaviy protsessorlarning ko‘p yadroli
imkoniyatlaridan foydalanish uchun ishlatiladi.
Atomicity nima?
Atomicity so‘zi dasturlashda biror operatsiyaning buzilmaslik xususiyatini
anglatadi. Ya’ni, biror amal yoki tranzaksiya to‘liq bajarilishi kerak — agar u 
muvaffaqiyatli yakunlanmasa, hech qanday o‘zgartirish amalga oshirilmaydi. 
Bu xususiyat ko‘pincha multithreading dasturlarda ma’lumotlarning yaxlitligini
(data integrity) ta’minlash uchun juda muhimdir.
bool = true; // atomic operation
counter = 10; // atomic operation
counter = counter +1; // not atomic operation
lock.lock();
counter = counter +1; // atomic operation
lock.unlock();
synchronized(lock) {
counter = counter +1; // atomic operation
}
Atomicity ni taminlash uchun lock va
synchronized dan foydalanishimiz mumkin.
Atomics in Java
Atomik operatsiya — bu bir butun sifatida bajariladigan va boshqa oqimlar
(threads) tomonidan yarim yo‘lda aralashib bo‘lmaydigan amal. Agar bir
nechta threads bir xil o‘zgaruvchiga murojaat qilsa, atomiklik ularning bir-biriga
xalaqit berishini oldini oladi. Atomicityni taminlash uchun Java’da
java.util.concurrent.atomic package class laridan foydalaniladi.
java.util.concurrent.atomic paketi Java(1.5)
Bu paketda atomik operatsiyalarni amalga oshirish uchun maxsus sinflar
mavjud. Ular sinxronizatsiya (synchronized) ga qaraganda samaraliroq
ishlaydi, chunki ular "Compare-And-Swap" (CAS) deb ataladigan apparat 
darajasidagi mexanizmdan foydalanadi. Lock-free va wait-free
algoritmlariga asoslangan
java.util.concurrent.atomic package main classes
• AtomicInteger — Butun sonlar bilan ishlash uchun. 
• AtomicLong — Uzun butun sonlar bilan ishlash uchun. 
• AtomicBoolean — Mantiqiy qiymatlar (true/false) bilan ishlash uchun. 
• AtomicReference — Har qanday ob’ektga havola (reference) bilan ishlash
uchun. 
• AtomicIntegerArray, AtomicLongArray — Massivlar bilan ishlash uchun.
Asosiy metodlar
AtomicInteger sinfida quyidagi foydali metodlar mavjud:
• get() — Joriy qiymatni qaytaradi.
• set(int newValue) — Yangi qiymat o‘rnatadi.
• incrementAndGet() — Qiymatni 1 ga oshiradi va yangi qiymatni qaytaradi.
• getAndIncrement() — Joriy qiymatni qaytaradi, keyin 1 ga oshiradi.
• addAndGet(int delta) — Berilgan qiymatga oshiradi va natijani qaytaradi.
• compareAndSet(int expect, int update) — Agar joriy qiymat expect ga teng bo‘lsa, 
uni update ga o‘zgartiradi.
compareAndSet misoli
Compare-And-Swap (CAS) nima?
CAS — bu atomik operatsiyalarning asosiy mexanizmi. U quyidagicha
ishlaydi:
1.Joriy qiymat o‘qiladi (masalan, 5).
2.Yangi qiymat hisoblanadi (masalan, 6).
3.Agar o‘qilgan qiymat hali o‘zgarmagan bo‘lsa (ya’ni 5 bo‘lsa), yangi
qiymat (6) yoziladi.
Bu jarayon bir qadamda amalga oshiriladi, shuning uchun boshqa oqimlar
aralashib bo‘lmaydi.
Boshqa Atomic sinflar
1. AtomicLong
AtomicInteger ga o‘xshaydi, lekin long tipidagi qiymatlar bilan ishlaydi.
2. AtomicBoolean
Mantiqiy qiymatlarni atomik tarzda o‘zgartirish uchun ishlatiladi.
3. AtomicReference
Har qanday ob’ekt bilan ishlaydi.
4. AtomicIntegerArray
Massivdagi elementlarni atomik tarzda boshqaradi.
Atomics qachon ishlatiladi?
• Multithreaded dasturlarda o‘zgaruvchilarni sinxronizatsiyasiz boshqarish
kerak bo‘lganda.
• Oddiy synchronized bloklardan ko‘ra yuqori samaradorlik talab qilinganda.
• Kichik va tez operatsiyalar uchun (masalan, hisoblagichlar).
Afzalliklari:
• Sinxronizatsiyaga qaraganda tezroq (lock-free).
• Oddiy va ishlatish uchun qulay.
Kamchiliklari:
• Murakkab operatsiyalarni (masalan, bir nechta o‘zgaruvchilarni birgalikda
o‘zgartirish) qo‘llab-quvvatlamaydi.
• CAS’da "ABA problem" deb ataladigan muammo yuzaga kelishi mumkin (lekin
bu kam uchraydi).
Thread-safe nima?
"Thread-safe" degani, bir class, metod yoki ob’ekt bir nechta thread tomonidan
bir vaqtning o‘zida ishlatilganda ham to‘g‘ri va xavfsiz ishlashi. Ya’ni, 
ma’lumotlarning buzilishi (data corruption), race condition yoki boshqa
muammolar yuzaga kelmaydi.
Thread-safe bo‘lish uchun:
• Thread lar o‘rtasida resurslarga murojaat sinxronlashtirilgan bo‘lishi kerak.
• Yoki ichki dizayn shunday bo‘lishi kerakki, bir nechta thread’lar bir-biriga
xalaqit bera olmasin.
Thread-safe collections:
• Vector
• HashTable
• ConcurrentHashMap
• ConcurrentSkipListMap
• ConcurrentSkipSetMap
• ConcurrentLinkedQueue
• LinkedBlockingQueue
• LinkedBlockingDeque
• ArrayBlockingQueue
• PriorityBlockingQueue
• ….
Thread-safe collections:
• Vector
• Collections.synchronizedList()
• Collections.synchronizedSet()
• Collections.synchronizedMap()
• ….
Thread-unsafe nima?
"Thread-unsafe" degani, bir class yoki metod bir nechta thread tomonidan bir
vaqtning o‘zida ishlatilganda noto‘g‘ri natija berishi yoki xatolarga olib kelishi
mumkin. Bunday holatda ma’lumotlar yaxlitligi (data integrity) buziladi, chunki
thread’lar bir-birining ishiga aralashadi.
Immutable classes
Immutable nima?
Immutable deganda biror narsa yaratilgandan so‘ng uning holati, 
qiymati yoki tuzilishi o‘zgartirilmasligi tushuniladi. Masalan, dasturlashda
"immutable object" (o‘zgarmas ob’ekt) deganda, ob’ektning qiymati
belgilangandan keyin uni qayta o‘zgartirib bo‘lmaydigan holat nazarda
tutiladi. Bu xavfsizlik, aniqlik va ma’lumotlarning barqarorligini ta’minlash
uchun muhimdir.
Immutable class nima?
Immutable class — bu dasturlashda bir marta yaratilgandan so‘ng
uning holati (ya’ni ichidagi ma’lumotlar yoki xususiyatlar) o‘zgartirib
bo‘lmaydigan class’dir. Bu class’ning ob’ektlari “read-only” (faqat
o‘qish uchun) xususiyatiga ega bo‘ladi. Masalan, Java dasturlash tilida
String, Integer, yoki LocalDateTime kabi sinflar immutable hisoblanadi.
Immutable classning asosiy maqsadi — ob’ektning barqarorligini
ta’minlash va tasodifiy yoki xato o‘zgarishlarning oldini olish.
Immutable class yaratish uchun quyidagi qoidalarga rioya qilish kerak:
1. Class "final" bo‘lishi kerak:
• Sinfni final deb e’lon qilish orqali undan voris sinf (subclass) yaratishni taqiqlaymiz. Bu sinfning xatti￾harakatlarini o‘zgartirishning oldini oladi.
2. Barcha maydonlar (fields) "private" va "final" bo‘lishi kerak:
• Maydonlar tashqaridan kirib o‘zgartirilmasligi uchun private qilinadi. 
• Qiymatlarni bir marta belgilab, keyin o‘zgartirib bo‘lmasligi uchun final qo‘shiladi. 
3. Setter metodlari bo‘lmasligi kerak:
• Immutable ob’ektlar faqat "getter" metodlariga ega bo‘ladi, ya’ni qiymatni o‘qish mumkin, lekin
o‘zgartirish mumkin emas. 
4. Konstruktor orqali barcha qiymatlar boshlang‘ich holatda belgilanadi:
• Ob’ekt yaratilganda barcha maydonlarga qiymat beriladi va keyin bu qiymatlar o‘zgarmaydi. 
5. Agar maydonlar o‘zgaruvchan (mutable) ob’ektlarga ishora qilsa, ularning nusxasi qaytariladi:
• Masalan, agar sinf ichida List kabi o‘zgaruvchan ob’ekt bo‘lsa, uni to‘g‘ridan-to‘g‘ri qaytarmay, uning
yangi nusxasini (deep copy) qaytarish kerak.
Misolda:
• Person classi final qilingan, ya’ni undan voris class 
yaratib bo‘lmaydi.
• name va age maydonlari private va final, shuning
uchun tashqaridan o‘zgartirib bo‘lmaydi.
• Qiymatlar faqat konstruktor orqali belgilanadi.
• Faqat getName() va age() kabi getter metodlari
mavjud.
Immutable Classning afzalliklari:
1. Thread-safe (xavfsiz multithreading ishlash):
• Immutable ob’ektlar o‘zgarmas bo‘lgani uchun bir nechta thread 
ulardan bir vaqtda muammosiz foydalana oladi.
2. Xavfsizlik:
• Tashqi kod ob’ekt ichidagi ma’lumotlarni o‘zgartira olmaydi.
3. Oddiylik:
• Ob’ektning holati o‘zgarmasligi tufayli uning xatti-harakatini bashorat
qilish oson.
4. Keshlash uchun qulay:
• Masalan, String class’ida Java ichki kesh (string pool) ishlatadi, chunki
ular o‘zgarmaydi.
5. Ma’lumotlarning yaxlitligi:
• Tasodifiy o‘zgarishlar bo‘lmaydi.
Immutable Class’ning kamchiliklari
1. Resurse sarfi oshishi:
• Har bir o‘zgarish uchun yangi ob’ekt yaratish kerak, bu ko‘p
xotira talab qilishi mumkin.
• Masalan, Stringda s = s + "test"; deb yozsangiz, yangi String 
ob’ekti yaratiladi.
2. Murakkablik:
• Agar sinf ichida ko‘p o‘zgaruvchan ob’ektlar (masalan, List, Map) 
bo‘lsa, ularning nusxasini qaytarish uchun qo‘shimcha kod
yozish kerak.
Immutable Class qachon ishlatiladi?
• Ma’lumotlarning o‘zgarmasligi muhim bo‘lsa (masalan, konfiguratsiya
sozlamalari).
• Multithreaded dasturlarda.
• Ob’ektni keshlash yoki xesh jadvalida (HashMap) kalit sifatida
ishlatish uchun.
Developer: Tokhir Asadov (Java Software Engineer)
Company: pdp.uz | javatuz.com
Email:guvalakat1603@gmail.com
Telegram: @Asadov_Tokhir
Thank you for learning with us.
