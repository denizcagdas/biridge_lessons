# Proje notları

Bu depo briç ders notlarını Markdown olarak tutar.

## PDF → Markdown kuralı

Kullanıcı bir ders PDF'i paylaştığında, ayrıca sorulmasına gerek kalmadan:

1. PDF'in tüm içeriğini (metinler, tablolar, örnek eller, sorular ve cevaplar) eksiksiz ve aslına sadık şekilde Markdown'a aktar. Görsel diyagramları (masa düzeni, löveler, karar ağaçları) tablo veya kod bloğu ile temsil et; soruların cevaplarını `<details>` içine koy.
2. Dosyayı `dersler/NN-kisa-baslik.md` olarak kaydet (NN = PDF'teki ders numarası, kebab-case, Türkçe karakterler ASCII'ye çevrilmiş).
3. `README.md` içindeki ders tablosuna yeni dersi ekle.
4. Yeni ders bir konuşma anlaşması getiriyorsa `konusma-akisi.md` içindeki ilgili adımı güncelle (yeni konuysa "Henüz işlenmeyen konular" listesinden çıkar).
5. Commit'le ve çalışma branch'ine push'la.

İçerik Türkçe kalır; slaytlardaki ifadeler değiştirilmez.
