# Travel Two Roots Georgia

სტატიკური ვებპლატფორმა **Two Roots Travel Georgia**-სთვის (`index.html` და `great-experience-east-africa.html`), რომელიც აერთიანებს საქართველოს მარშრუტებს, საერთაშორისო მიმართულებებსა და აღმოსავლეთ აფრიკის პროგრამას (**GREAT EXPERIENCE EAST AFRICA**).

## სტრუქტურა და ფაილები
* `index.html` — მთავარი ერთფაილიანი ვებგვერდი (ჩაშენებული CSS და Vanilla JS), ფიქსირებული ჰედერით, გარეთ გამოტანილი ენების გადამრთველით (`ქარ`, `EN`, `РУС`, `عربي`), მობილური მენიუთი (`#mobileNav`), საქართველოს 6 მარშრუტით, 6 მიმართულებით, Private Aviation ბლოკით, `#news` სექციით (მოდალი + inline drawer) და `#book` ფორმით.
* `great-experience-east-africa.html` — გამოყოფილი გვერდი (*აღმოსავლეთ აფრიკის დიდი თავგადასავალი*), 10-დღიანი / 9-ღამიანი საორიენტაციო კენიის მარშრუტით, უგანდის/ტანზანიის/ზანზიბარის დამატებებით, FAQ-ით და 4-ეტაპიანი (`A–D`) მოთხოვნის ფორმით.
* პარტნიორის აქტივები (ძირეულ დირექტორიაში):
  * `1000034736.jpg` — Great Times Tours & Travel-ის ლოგო;
  * `1000020859.jpg` — Safari ავტომობილის ფოტო.
* სხვა დაკავშირებული სურათები (როგორც გამოყენებულია `index.html`-ის მასივებსა და ჰედერში): `Screenshot_20261130_091925_ChatGPT.jpg`, `Screenshot_20261201_191014_Chrome.jpg` და `GEORGIA_ROUTES` / `OUT_DESTS` ფაილები.

## ტექნიკური დეტალები
* **ენები და RTL:** `ka`, `en`, `ru`, `ar` (`dir="rtl"` არაბულისთვის), შენახვა `localStorage`-ში (`tworoots_lang`, `tworoots_ea_drawer`, `tworoots_selected_trip`).
* **ფორმები და გაგზავნა:** სერვერული ბაზა არ გამოიყენება; მოთხოვნები ფორმირდება კლიენტის მხარეს და იხსნება `wa.me` ან `mailto:`-ში.
* **შეზღუდვები:** ფრეიმვორკებისა და ბექენდის გარეშე; ცვლილებები ეხება მხოლოდ `Travel-Two-Roots-Georgia-` რეპოზიტორიას (`Two-Roots-Travel-Georgia` და `README.md` უცვლელია).

## გაშვება
1. მოათავსეთ `index.html`, `great-experience-east-africa.html` და ყველა მითითებული სურათი ერთ დირექტორიაში (რეგისტრის/case-ის ზუსტი დაცვით, 404-ის თავიდან ასაცილებლად).
2. გამოაქვეყნეთ GitHub Pages-ზე ან გახსენით ლოკალური HTTP სერვერით.

## კონტაქტები
* **WhatsApp / ტელეფონი:** +995 599 42 67 82
* **ელფოსტა:** tworoots.travel.georgia@gmail.com
* **ადგილობრივი პარტნიორი:** Great Times Tours & Travel (`https://greattimestravel.co.ke/`)
