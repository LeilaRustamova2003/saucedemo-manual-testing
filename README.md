# SauceDemo: Manual Testing

[SauceDemo](https://www.saucedemo.com) demo internet-mağazasının manual test layihəsi.

## Test olunan funksiyalar

- Login və Logout
- Məhsulların siyahısı və məhsul detalları
- Məhsulların sıralanması
- Səbət (Cart)
- Checkout prosesi

## Sənədlər

- [Test Plan](test-plan.md)
- [Checklist](checklist.md)
- [Bug Reports](bug-reports/)
- [Test Cases](test-cases.md)
- [Test Summary Report](test-summary.md)

## Test mühiti

- **Browser:** Google Chrome 159.0.8154.113
- **Operating System:** Windows 11 (26H2)

## Test nəticəsi: 10 bug

| ID | Bug | Severity |
|---|---|---|
| 001 | Məhsul səhifəsindən geri qayıtdıqda sıralama sıfırlanır | Minor |
| 002 | Boş səbətlə checkout prosesinə başlamaq mümkündür | Major |
| 003 | Checkout sahələrində format yoxlaması yoxdur | Major |
| 004 | Bir istifadəçinin səbəti digər istifadəçiyə görünür | Major |
| 005 | Məhsullar siyahısında bütün şəkillər it şəklidir | Major |
| 006 | Məhsula klik etdikdə yanlış məhsul səhifəsi açılır | Critical |
| 007 | ITEM NOT FOUND səhifəsində it şəkli göstərilir | Major |
| 008 | Add to cart / Remove düymələri işləmir | Critical |
| 009 | Bütün sıralama variantları işləmir | Major |
| 010 | Last Name məlumatı First Name sahəsinə düşür və checkout bloklanır | Critical |

**Qeyd:** BUG-005-dən BUG-010-a qədər olan problemlər `problem_user` hesabı ilə aşkar edilib.
