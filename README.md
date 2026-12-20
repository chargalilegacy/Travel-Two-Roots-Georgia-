# Two Roots Travel Georgia

ვებ-პლატფორმა **Two Roots Travel Georgia**-სთვის (`index.html`) — მოიცავს კერძო მოგზაურობებს საქართველოში (`#georgia`), პირადად დაგეგმილ მარშრუტებს ახლო აღმოსავლეთსა და ეგზოტიკურ აფრიკაში (`#beyond`), `Private Aviation` ბლოკს, მრავალენოვან ავტორისეული პოსტების სექციას (`#news`) და დაჯავშნა/კონტაქტის სექციას (`#book`).

- **Live Site:** https://chargalilegacy.github.io/Travel-Two-Roots-Georgia-/
- **Repository:** https://github.com/chargalilegacy/Travel-Two-Roots-Georgia-

## ძირითადი სექციები და ფუნქციონალი

- **4-ენოვანი ინტერფეისი (`ქარ` / `EN` / `РУС` / `عربي`):** სრული გადართვა ქართულ, ინგლისურ, რუსულ და არაბულ (`dir="rtl"`) ენებს შორის — მათ შორის `#news` სექციაზე, ბარათზე, გასაშლელ ბლოკსა და მოდალზე.
- **საქართველოს მარშრუტები (`#georgia`):** ინტერაქტიული ბარათები (*ჩარგალი და ვაჟა-ფშაველას ბუნება და შემოქმედება*, *ყაზბეგის ხედები და მთის მარშრუტები*, *ცხენებით გასეირნება მთაში*, *ჯომარდობა*, *სტუმრის დახვედრა და ტრადიციული სუფრა*, *მთის ხედები და მიმოსვლის მარშრუტები*) დეტალური მოდალით (`#detailModal`) და 4 ძირითადი ღირებულებით (`.pillars`).
- **ახლო აღმოსავლეთი და ეგზოტიკური აფრიკა (`#beyond`):**
  - **Private Aviation & Exclusive Travel** ბლოკი (`https://raw.githubusercontent.com/chargalilegacy/Two-Roots-Travel-Georgia/main/Screenshot_20261209_000414_ChatGPT.jpg`).
  - **6 მიმართულების ბარათი:** კენია, უგანდა, ტანზანია, ეგვიპტე, დუბაი და იორდანია.
  - **პარტნიორის ბლოკი:** Great Times Tours & Travel (`Screenshot_20261201_191014_Chrome.jpg` და https://greattimestravel.co.ke/).
- **ავტორისეული პოსტები / Editor's Travel Selection (`#news`):**
  - რჩეული პუბლიკაცია: **აღმოსავლეთ აფრიკის დიდი თავგადასავალი (`GREAT EXPERIENCE EAST AFRICA`)** — *კენია • უგანდა • ტანზანია • ზანზიბარი*.
  - სრული ტექსტის წაკითხვა შესაძლებელია როგორც მოდალურ ფანჯარაში (`#detailModal`), ისე გვერდზევე გასაშლელ ბლოკში (`#eastAfricaArticleDrawer`), ხოლო დაჯავშნაზე გადასვლისას მარშრუტი ავტომატურად ივსება `#book` ფორმაში.
- **კონტაქტი და მოთხოვნის გაგზავნა (`#book`):** პირდაპირი კონტაქტები ასლის გადაღების ღილაკებით (`.copy-btn`) და ფორმა (`#form`) WhatsApp-ში (`#sendWa`) ან ელფოსტაზე (`#sendMail`) გასაგზავნად.
- **ფუტერი:** ბმულები **Chargali Legacy**, **Two Roots Natakhtari** და **Chargali Select** გვერდებზე.

## ცვლილებების ისტორია

- ამოღებულია ძველი `Unified Feed Stand-By · 6h Cycle` ბლოკი და სინქრონიზაციის სკრიპტები.
- დამატებულია `EDITORIAL_FEATURES` სექცია სრული `ka`, `en`, `ru` და `ar` თარგმანებით (`renderEditorialSection()`), რომელიც ენის გადართვისას (`applyLang()`) სინქრონულად განახლდება.
