# sudoku-sat-solver
Sudoku fotoğrafını Gemini API ile okuyup, bulmacayı SAT problemine çevirerek **tüm çözümlerini** bulan Python uygulaması.

## Özellikler
- Sudoku görselinden (PNG/JPG) 9x9 ızgarayı otomatik okuma (Gemini 2.5 Flash)
- Okunan ızgarayı CNF formuna (SAT problemi) dönüştürme
- PySAT (Glucose3) ile bulmacanın tüm çözümlerini bulma
- Tkinter arayüzü ile görsel seçme, Matplotlib ile her çözümü çizdirme
- OCR çıktısı hatalıysa anlaşılır hata mesajı gösterme

## Nasıl Çalışır?
1. **OCR:** Seçilen görsel Gemini'ye gönderilir, 0-9 arası sayılardan oluşan 9x9 matris istenir (0 = boş hücre). Çıktı doğrulanır.
2. **CNF kodlama:** Her (satır, sütun, rakam) üçlüsü için bir boolean değişken tanımlanır (`81*i + 9*j + n`). Şu kısıtlar eklenir:
   - Her hücrede en az bir, en fazla bir rakam bulunur
   - Her satırda, sütunda ve 3x3 blokta her rakam en az bir kez geçer
   - Görselde okunan sayılar sabit (unit clause) olarak eklenir
3. **Çözme:** Glucose3 ile çözüm bulunur, bulunan çözüm engellenerek (blocking clause) çözüm kalmayana kadar döngü devam eder. Böylece birden fazla çözümü olan bulmacalarda hepsi listelenir.
4. **Gösterim:** Bulunan her çözüm Matplotlib ile ayrı pencerede çizilir.

## Kullanılan Teknolojiler
Python, PySAT (Glucose3), Google Gemini API, Tkinter, Matplotlib, Pillow

## Sınırlamalar
- OCR sonucu Gemini'nin okuma doğruluğuna bağlıdır; net ve düz çekilmiş görseller en iyi sonucu verir.
- Çok sayıda çözümü olan (ör. neredeyse boş) bulmacalarda her çözüm ayrı pencere açtığı için sonuçlar kalabalık olabilir.

## Proje Hakkında
Üniversite dersi kapsamında 2 kişilik ekip projesi olarak geliştirildi.
Ekip arkadaşı: Sena Nur Mutlu
