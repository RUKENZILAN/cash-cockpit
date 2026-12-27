# 13 haftalık nakit kokpiti / 13-week cash cockpit

[Türkçe](#türkçe) · [English](#english)

## Türkçe

Önümüzdeki 13 haftanın nakit akışını tahmin eden tek sayfalık bir araç. Nakdin hangi hafta asgari seviyenin altına indiğini ve ne kadar ek finansman gerektiğini gösterir.

Ekranda ilk gördüğünüz rakamlar **uydurma örnek verilerdir**.

### Kullanım

1. "Boş başla" ile örnekleri silin. Düğme onay için ikinci kez basmanızı ister.
2. Başlangıç haftasını, açılış nakdini ve asgari nakdi girin.
3. Tahsilat ve ödemeleri "Kalem ekle" ile ya da CSV dosyasından yükleyin.
4. Senaryo kaydırıcılarıyla gecikmeyi, tahsilat oranını ve ödeme değişimini deneyin.

Sağ üstteki **TR / EN** düğmesi dili değiştirir. Dil tercihi yalnızca kendi tarayıcınızda saklanır. Kendi yazdığınız kalem adları çevrilmez.

### CSV biçimi

Ayraç noktalı virgüldür. Tarih `GG.AA.YYYY` veya `YYYY-AA-GG` olabilir.

```csv
ad;tür;tutar;ilk tarih;sıklık
Yurt içi tahsilat;Tahsilat;4300000;2026-12-29;Haftalık
Maaşlar;Ödeme;4800000;05.01.2027;Aylık
```

- **Tür:** Tahsilat, Ödeme
- **Sıklık:** Tek sefer, Haftalık, 2 haftada bir, Aylık (boş bırakılırsa Tek sefer)
- İngilizce karşılıkları da kabul edilir.

Örnek veriler ekrandayken CSV yüklerseniz örnekler silinir. Kendi kalemleriniz varsa yeni satırlar onlara eklenir, bu yüzden aynı dosyayı iki kez yüklemeyin.

### Hesaplama

- Haftalar, başlangıç tarihinden itibaren 7 günlük dilimlerdir.
- Kapanış = açılış + tahsilat − ödeme.
- Aylık kalemler her ay aynı günde tekrarlanır. O gün ayda yoksa ayın son günü alınır.
- Tahsilat gecikmesi tahsilatları ileri kaydırır. 13 haftanın dışına taşan tutar hesaba girmez.
- Başlangıçtan önceki tek seferlik kalemler hesaba girmez.
- Gereken ek finansman = asgari nakit − en düşük hafta sonu nakit (negatifse sıfır).
- Hafta içindeki günlük dalgalanma hesaplanmaz.
- Resmi tatil ve vade kaydırmaları dikkate alınmaz.

### Veri ve paylaşım

Plan sayfanın kendi veritabanında saklanır. Veritabanı kullanılamıyorsa yalnızca tarayıcınızda kalır. Sayfayı paylaşırsanız görenler kayıtlı rakamları da okuyabilir. Yedek için "CSV indir" düğmesini kullanın. CSV yalnızca kalemleri içerir; açılış ve asgari nakdi içermez.

## English

A single-page tool that forecasts cash flow for the next 13 weeks. It shows which week cash drops below your minimum and how much extra funding you need.

The figures you see at first are **made-up sample data**.

### How to use

1. Clear the samples with "Start empty". Press it a second time to confirm.
2. Enter the first week, opening cash and minimum cash.
3. Add receipts and payments with "Add item", or import a CSV.
4. Use the scenario sliders to test delays, collection rate and changes in payments.

The **TR / EN** toggle at the top right switches the language. The choice is stored only in your browser. Item names you typed are not translated. Amounts are in Turkish lira.

### CSV format

Fields are separated by semicolons. Dates can be `DD.MM.YYYY` or `YYYY-MM-DD`.

```csv
name;type;amount;first date;frequency
Domestic collections;Receipt;4300000;2026-12-29;Weekly
Salaries;Payment;4800000;05.01.2027;Monthly
```

- **Type:** Receipt, Payment
- **Frequency:** One-off, Weekly, Every 2 weeks, Monthly (empty means One-off)
- The Turkish equivalents are also accepted.

Importing while the sample data is on screen replaces the samples. If you already have your own items, the new rows are added to them, so don't import the same file twice.

### How it calculates

- Weeks are 7-day blocks counted from the first date.
- Closing = opening + receipts − payments.
- Monthly items repeat on the same day each month, or on the last day if the month is shorter.
- A collection delay shifts receipts later. Amounts pushed past week 13 are left out.
- One-off items dated before the start are left out.
- Extra funding needed = minimum cash − lowest week-end cash (zero if negative).
- Day-to-day swings within a week are not modelled.
- Public holidays and due-date shifts are not applied.

### Data and sharing

The plan is stored in the page's own database. If that is unavailable, it stays in your browser only. Anyone you share the page with can read the saved figures. Use "Download CSV" for a backup. The CSV holds the items only, not opening or minimum cash.
