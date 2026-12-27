# SauceDemo – Test Summary Report

## 1. Project Overview

- **Project:** SauceDemo Manual Testing
- **Website:** https://www.saucedemo.com
- **Testing Type:** Manual Testing
- **Browser:** Google Chrome 159.0.8154.113
- **Operating System:** Windows 11 (26H2)
- **Test Users:** standard_user, problem_user, locked_out_user

## 2. Test Scope

Aşağıdakı funksionallıqlar test edilmişdir:

- Login və Logout
- Product Listing və Product Details
- Product Sorting
- Add to Cart və Remove funksiyaları
- Cart əməliyyatları və User Cart Isolation
- Checkout prosesi və Form Validation
- Order Completion

## 3. Test Execution Summary

Ümumilikdə 41 Test Case icra edilmişdir.

| Metric | Result |
|---|---:|
| Total Test Cases | 41 |
| Passed | 31 |
| Failed | 10 |
| Pass Rate | 75.61% |
| Fail Rate | 24.39% |
| Total Bugs Reported | 10 |

## 4. Critical Bugs

Aşağıdakı Critical problemlər aşkar edilmişdir:

| Bug ID | Description | Severity | Priority |
|---|---|---|---|
| BUG-006 | Məhsula klik etdikdə yanlış Product Details səhifəsi açılır | Critical | High |
| BUG-008 | Bəzi məhsullarda Add to Cart və Remove düymələri işləmir | Critical | High |
| BUG-010 | Last Name sahəsinə yazılan mətn First Name sahəsinə düşür və Checkout prosesi bloklanır | Critical | High |

## 5. Other Identified Bugs

| Bug ID | Description | Severity |
|---|---|---|
| BUG-001 | Product Details səhifəsindən geri qayıtdıqda Product Sorting sıfırlanır | Minor |
| BUG-002 | Boş Cart ilə Checkout prosesinə başlamaq mümkündür | Major |
| BUG-003 | Checkout sahələri yanlış formatlı məlumatları qəbul edir | Major |
| BUG-004 | Bir istifadəçinin Cart məlumatları digər istifadəçiyə görünür | Major |
| BUG-005 | Bütün məhsullar üçün eyni it şəkli göstərilir | Major |
| BUG-007 | ITEM NOT FOUND səhifəsində it şəkli göstərilir | Major |
| BUG-009 | Bütün Product Sorting variantları işləmir | Major |

## 6. Overall Test Result

Test prosesi zamanı ümumilikdə 10 Bug aşkar edilmişdir.

Ən ciddi problemlər Product Navigation, Cart Operations və Checkout funksionallıqları ilə bağlıdır. Bundan əlavə, `problem_user` hesabında bir neçə ciddi problem müşahidə edilmişdir.

41 Test Case-dən 31-i Passed, 10-u isə Failed nəticəsi ilə tamamlanmışdır. Bu nəticələr tətbiqin bəzi vacib funksionallıqlarının gözlənildiyi kimi işləmədiyini göstərir.

**Final Status: FAILED**

**Recommendation:** Aşkar edilmiş Bug-lar aradan qaldırılmalı və müvafiq funksionallıqlar yenidən Retest edilməlidir. Tətbiq Release üçün hazır hesab edilməzdən əvvəl bütün Critical problemlər həll olunmalıdır.
