# SauceDemo – Test Cases

## Test mühiti

- **Website:** https://www.saucedemo.com
- **Browser:** Google Chrome 159.0.8154.113
- **Operating System:** Windows 11 (26H2)
- **Test users:** standard_user, problem_user, locked_out_user

---

## 1. Login Test Cases

| ID | Test Case | Steps  | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC-LOGIN-001 | Düzgün məlumatlarla login | standard_user və düzgün parol daxil et, Login bas | Məhsullar səhifəsi açılır | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-LOGIN-002 | Yanlış parol ilə login | Düzgün username və yanlış parol daxil et | Xəta mesajı göstərilir | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-LOGIN-003 | Yanlış username ilə login | Yanlış username və düzgün parol daxil et | Xəta mesajı göstərilir | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-LOGIN-004 | Boş sahələrlə login | Hər iki sahəni boş saxla və Login bas | Username is required mesajı göstərilir | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-LOGIN-005 | Password sahəsinin boş olması | Username daxil et, parolu boş saxla | Password is required mesajı göstərilir | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-LOGIN-006 | Username sahəsinin boş olması | Username boş saxla, parol daxil et | Username is required mesajı göstərilir | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-LOGIN-007 | Bloklanmış istifadəçi ilə login | locked_out_user məlumatlarını daxil et | Bloklanma mesajı göstərilir | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-LOGIN-008 | problem_user ilə login | problem_user məlumatlarını daxil et | Məhsullar səhifəsi açılır | Gözlənilən nəticə müşahidə edildi | Pass |

---

## 2. Products Test Cases

**İlkin şərt:** standard_user ilə sistemə daxil olmaq.

| ID | Test Case | Steps  | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC-PRODUCT-001 | Məhsulların siyahıda göstərilməsi | Login et və məhsullar səhifəsini yoxla | 6 məhsul göstərilir | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-PRODUCT-002 | Məhsul məlumatlarının yoxlanılması | Məhsulların şəkil, ad, təsvir və qiymətlərini yoxla | Hər məhsulun məlumatları göstərilir | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-PRODUCT-003 | Məhsulun səbətə əlavə edilməsi | İstənilən məhsulda Add to cart bas | Məhsul səbətə əlavə olunur | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-PRODUCT-004 | Məhsulun səbətdən silinməsi | Əlavə edilmiş məhsulda Remove bas | Məhsul səbətdən silinir | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-PRODUCT-005 | Ad üzrə Z-A sıralama | Name (Z to A) seç | Məhsullar Z-dən A-ya sıralanır | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-PRODUCT-006 | Sıralamanın qorunması | Sıralama seç, məhsul detalına daxil ol və geri qayıt | Əvvəlki sıralama qorunur | Sıralama standart vəziyyətə qayıdır | Fail (BUG-001) |
| TC-PRODUCT-007 | Qiymət üzrə artan sıralama | Price (low to high) seç | Məhsullar ucuzdan bahaya sıralanır | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-PRODUCT-008 | Qiymət üzrə azalan sıralama | Price (high to low) seç | Məhsullar bahadan ucuza sıralanır | Gözlənilən nəticə müşahidə edildi | Pass |

---

## 3. Cart Test Cases

**İlkin şərt:** standard_user ilə sistemə daxil olmaq.

| ID | Test Case | Steps  | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC-CART-001 | Səbət sayğacının yoxlanılması | Məhsulu səbətə əlavə et | Səbət ikonundakı rəqəm artır | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-CART-002 | Səbətdə məhsul məlumatlarının yoxlanılması | Səbəti aç və məhsul məlumatlarını yoxla | Ad və qiymət məhsul siyahısı ilə eyni olur | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-CART-003 | Məhsulun səbətdən silinməsi | Səbətdə Remove bas | Məhsul silinir və sayğac azalır | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-CART-004 | Continue Shopping düyməsi | Səbətdə Continue Shopping bas | Məhsullar səhifəsi açılır | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-CART-005 | Səbətin yenilənmədən sonra qorunması | Məhsul əlavə et və F5 bas | Məhsul səbətdə qalır | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-CART-006 | Logout və yenidən login | Məhsul əlavə et, logout et və eyni istifadəçi ilə yenidən daxil ol | Səbətdəki məhsullar qalır | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-CART-007 | Boş səbətlə checkout | Bütün məhsulları sil və Checkout bas | Checkout prosesinə keçid mümkün olmamalıdır | Checkout səhifəsi açılır | Fail (BUG-002) |

---

## 4. Checkout Test Cases

**İlkin şərt:** standard_user ilə login etmək və səbətə ən azı bir məhsul əlavə etmək.

| ID | Test Case | Steps  | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|
| TC-CHECKOUT-001 | Checkout məlumatlarının daxil edilməsi | First Name, Last Name və Zip doldur, Continue bas | Overview səhifəsi açılır | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-CHECKOUT-002 | First Name sahəsinin boş yoxlanılması | First Name boş saxla, digər sahələri doldur və Continue bas | Xəta mesajı göstərilir | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-CHECKOUT-003 | Last Name sahəsinin boş yoxlanılması | Last Name boş saxla, digər sahələri doldur və Continue bas | Xəta mesajı göstərilir | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-CHECKOUT-004 | Zip sahəsinin boş yoxlanılması | Zip boş saxla, digər sahələri doldur və Continue bas | Xəta mesajı göstərilir | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-CHECKOUT-005 | Checkout sahələrinin format yoxlaması | Ad və soyad yerinə rəqəm, Zip yerinə hərf daxil et | Yanlış format qəbul edilməməlidir | Məlumatlar qəbul edilir və Overview açılır | Fail (BUG-003) |
| TC-CHECKOUT-006 | Your Information səhifəsində Cancel | Cancel düyməsinə bas | Səbət səhifəsinə qayıdır | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-CHECKOUT-007 | Overview səhifəsində Cancel | Overview səhifəsində Cancel bas | Məhsullar səhifəsinə qayıdır | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-CHECKOUT-008 | Item total hesablanması | Overview səhifəsində məhsul qiymətlərinin cəmini yoxla | Item total qiymətlərin cəminə bərabərdir | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-CHECKOUT-009 | Sifarişin tamamlanması | Finish düyməsinə bas | Təsdiq mesajı göstərilir və səbət boşalır | Gözlənilən nəticə müşahidə edildi | Pass |

---

## 5. Logout Test Cases

**İlkin şərt:** standard_user ilə sistemə daxil olmaq.

| ID | Test Case | Addımlar | Gözlənilən nəticə | Faktiki nəticə | Status |
|---|---|---|---|---|---|
| TC-LOGOUT-001 | Logout funksiyasının yoxlanılması | Menyudan Logout seç | Login səhifəsi açılır | Gözlənilən nəticə müşahidə edildi | Pass |
| TC-LOGOUT-002 | Logout-dan sonra geri qayıtma | Logout et və brauzerin Back düyməsinə bas | Məhsullar səhifəsinə giriş mümkün olmur | Gözlənilən nəticə müşahidə edildi | Pass |

---

## 6. problem_user Test Cases

**İlkin şərt:** problem_user ilə sistemə daxil olmaq.

| ID | Test Case | Addımlar | Gözlənilən nəticə | Faktiki nəticə | Status |
|---|---|---|---|---|---|
| TC-PROBLEM-001 | İstifadəçilər arasında səbət məlumatlarının ayrılması | standard_user ilə məhsul əlavə et, logout et və problem_user ilə login olub səbəti aç | Digər istifadəçinin məhsulları görünməməlidir | standard_user hesabının məhsulu problem_user səbətində görünür | Fail (BUG-004) |
| TC-PROBLEM-002 | Məhsul şəkillərinin yoxlanılması | Məhsullar siyahısındakı bütün şəkilləri yoxla | Hər məhsulun özünə uyğun şəkli olmalıdır | Bütün məhsullarda it şəkli göstərilir | Fail (BUG-005) |
| TC-PROBLEM-003 | Məhsul detal səhifəsinin yoxlanılması | 6 məhsulun hər birinə ayrı-ayrılıqda klik et | Kliklənən məhsulun düzgün detal səhifəsi açılmalıdır | Başqa məhsul səhifəsi açılır və bir məhsulda ITEM NOT FOUND göstərilir | Fail (BUG-006) |
| TC-PROBLEM-004 | ITEM NOT FOUND səhifəsində şəkil yoxlanılması | Sauce Labs Fleece Jacket məhsuluna klik et | Məhsulun düzgün detal səhifəsi və uyğun şəkli göstərilməlidir | ITEM NOT FOUND mesajı və it şəkli göstərilir | Fail (BUG-007) |
| TC-PROBLEM-005 | Add to cart və Remove düymələrinin yoxlanılması | Reset App State et, 6 məhsulda Add to cart və Remove düymələrini yoxla | Bütün məhsullar əlavə və silinə bilməlidir | Bəzi məhsullarda Add to cart, digərlərində Remove işləmir | Fail (BUG-008) |
| TC-PROBLEM-006 | Bütün sıralama variantlarının yoxlanılması | 4 sıralama variantını ayrı-ayrılıqda seç | Məhsullar seçilmiş varianta uyğun sıralanmalıdır | Heç bir variant məhsulların sırasını dəyişmir | Fail (BUG-009) |
| TC-PROBLEM-007 | Checkout sahələrinin məlumatı düzgün saxlaması | Checkout-a keç, First Name doldur, sonra Last Name sahəsinə mətn yaz və Zip-i doldur | Hər sahə öz məlumatını saxlamalı və Continue ilə Overview açılmalıdır | Last Name boş qalır, daxil edilən mətn First Name sahəsindəki məlumatı əvəz edir. Continue növbəti səhifəyə keçmir | Fail (BUG-010) |

---

## Test Summary

- **Total Test Cases:** 41
- **Passed:** 31
- **Failed:** 10
- **Linked Bug Reports:** BUG-001 – BUG-010
