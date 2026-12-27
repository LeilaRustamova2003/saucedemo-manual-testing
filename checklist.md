# Checklist: SauceDemo

## Login

| № | Yoxlama | Status |
|---|---------|--------|
| 1 | Düzgün username (standard_user) və parol ilə login olunur | Pass |
| 2 | Düzgün username və yanlış parol ilə login olunmur, xəta mesajı çıxır | Pass |
| 3 | Yanlış username və düzgün parol ilə login olunmur, xəta mesajı çıxır | Pass |
| 4 | Hər iki sahə boş olduqda "Epic sadface: Username is required" çıxır | Pass |
| 5 | Username yazılıb, parol boş olduqda "Epic sadface: Password is required" çıxır | Pass |
| 6 | Username boş, parol yazıldıqda "Epic sadface: Username is required" çıxır | Pass |
| 7 | locked_out_user ilə login olunmur, bloklanma mesajı çıxır | Pass |
| 8 | problem_user ilə login olunur | Pass |

## Məhsullar

| № | Yoxlama | Status |
|---|---------|--------|
| 1 | Login-dən sonra 6 məhsul görünür | Pass |
| 2 | Hər məhsulun şəkli, adı, təsviri və qiyməti var | Pass |
| 3 | "Add to cart" edilən məhsul səbətə əlavə olunur | Pass |
| 4 | "Remove" edilən məhsul səbətdən silinir | Pass |
| 5 | "Name (Z to A)" seçildikdə məhsullar Z-dən A-ya sıralanır | Pass |
| 6 | Məhsul səhifəsindən geri qayıtdıqda seçilmiş sıralama (ad və qiymət) qalır | Fail (BUG-001) |
| 7 | "Price (low to high)" seçildikdə ucuzdan bahaya sıralanır | Pass |
| 8 | "Price (high to low)" seçildikdə bahadan ucuza sıralanır | Pass |

## Səbət

| № | Yoxlama | Status |
|---|---------|--------|
| 1 | Məhsul əlavə etdikdə səbət ikonundakı rəqəm artır | Pass |
| 2 | Səbətdəki ad və qiymət məhsul siyahısı ilə eynidir | Pass |
| 3 | Səbətdə "Remove" düyməsinə klik etdikdə, məhsul silinir səbət ikonundakı rəqəm azalır | Pass |
| 4 | "Continue Shopping" düyməsinə basdıqda məhsul səhifəsinə qayıdır | Pass |
| 5 | F5 basandan sonra səbət qalır | Pass |
| 6 | logout edib yenidən girəndə sebetdekiler qalır | Pass |
| 7 | Boş səbətlə Checkout etmək mümkün deyil | Fail (BUG-002) |

## Checkout

| № | Yoxlama | Status |
|---|---------|--------|
| 1 | Bütün sahələr doldurulduqda "Continue" növbəti səhifəyə keçir | Pass |
| 2 | First Name boş olduqda xəta mesajı çıxır | Pass |
| 3 | Last Name boş olduqda xəta mesajı çıxır | Pass |
| 4 | Zip boş olduqda xəta mesajı çıxır | Pass |
| 5 | Ad, soyad və Zip sahələri yanlış formatı qəbul etmir | Fail (BUG-003) |
| 6 | Your Information səhifəsində "Cancel" səbətə qaytarır | Pass |
| 7 | Overview səhifəsində "Cancel" məhsullar səhifəsinə qaytarır | Pass |
| 8 | Overview səhifəsində Item total məhsulların qiymətlərinin cəminə bərabərdir | Pass |
| 9 | "Finish"-dən sonra təsdiq mesajı və səbətin boşalması | Pass |

## Logout

| № | Yoxlama | Status |
|---|---------|--------|
| 1 | "Logout" etdikdə login səhifəsinə qayıdır | Pass |
| 2 | Logout-dan sonra brauzerin "Back" düyməsi ilə məhsullar səhifəsinə qayıtmaq olmur | Pass |

## problem_user

| № | Yoxlama | Status |
|---|---------|--------|
| 1 | Hər istifadəçinin səbəti yalnız özünə görünür | Fail (BUG-004) |
| 2 | Məhsul siyahısında şəkillər düzgündür | Fail (BUG-005) |
| 3 | Kliklənən məhsulun səhifəsi açılır | Fail (BUG-006) |
| 4 | Məhsul səhifəsində 6 məhsulun şəkli siyahıdakı ilə eynidir | Fail (BUG-007) |
| 5 | 6 məhsulun hamısında "Add to cart" və "Remove" işləyir | Fail (BUG-008) |
| 6 | 4 sıralama variantının hər biri məhsulları düzgün sıralayır | Fail (BUG-009) |
| 7 | Checkout sahələri yazılan mətni düzgün saxlayır | Fail (BUG-010) |
