Dosya Yapısı Açıklamaları
Proje, görevleri ayırarak daha düzenli ve yönetilebilir bir yapıya sahiptir. Bu yapı, her bir dosyanın belirli bir amaca hizmet etmesini sağlar.



main.py
Bu dosya, projenin ana yürütme noktasıdır. Bütün süreci yönetir ve diğer modüllerden fonksiyonları çağırarak veri hazırlama, model eğitimi ve değerlendirme adımlarını sırayla çalıştırır.

İçe Aktarmalar: Projenin diğer modüllerini (src/dataprocessing.py, src/modeltraining.py) ve temel kütüphaneleri (pandas, sklearn) buraya ekleyin.

Ana Akış Fonksiyonu: Veri setinin oluşturulması, eğitim ve test olarak ayrılması, özelliklerin hazırlanması, modelin eğitilmesi ve değerlendirilmesi gibi tüm aşamaları bu fonksiyonda çağırın.

Model Kaydı: Eğitim sonunda modeli ve TfidfVectorizer'ı models/ klasörüne kaydettiğinizden emin olun.

Giriş Noktası: Dosyanın doğrudan çalıştırıldığını kontrol eden if __name__ == "__main__": bloğu, projenin ana işlevini başlatır.






src/dataprocessing.py
Bu modül, adres verilerini temizleme, standartlaştırma ve duplike tespiti için gerekli öznitelikleri (features) oluşturmakla görevlidir.

İçe Aktarmalar: Yalnızca bu dosyanın ihtiyacı olan kütüphaneleri (pandas, re, Levenshtein, sklearn.feature_extraction.text) buraya ekleyin.

Sabitler: Adres kısaltmalarını genişletmek için kullanılan sözlük gibi sabitler dosyanın başında yer almalıdır.

Temizleme Fonksiyonları: Adresleri küçük harfe dönüştürme, özel karakterleri kaldırma ve kısaltmaları genişletme gibi işlemleri yapan fonksiyonları tanımlayın.

Veri Oluşturma Fonksiyonları: Ham veriden pozitif (duplike) ve negatif (farklı) adres çiftlerini içeren etiketli bir veri seti oluşturan ana fonksiyonu burada bulundurun.

Öznitelik Mühendisliği: Adres çiftleri arasındaki TF-IDF ve Jaro-Winkler benzerlik skorlarını hesaplayarak modelin kullanacağı sayısal öznitelik tablosunu oluşturan fonksiyonu ekleyin.



src/modeltraining.py
Bu modül, makine öğrenimi modelinin eğitim, değerlendirme ve tahmin süreçlerini yönetir. Veri temizleme veya özellik oluşturma gibi adımlar bu modülde yer almaz.

İçe Aktarmalar: Sadece modelin eğitimi ve değerlendirmesi için gerekli olan kütüphaneler (lightgbm, sklearn.metrics, matplotlib, seaborn) buraya aittir.

Model Eğitimi: Eğitim özelliklerini ve etiketlerini alarak LightGBM modelini eğiten ve eğitilmiş modeli döndüren bir fonksiyon yazın.

Model Değerlendirme: Modelin performansını (doğruluk, kesinlik, karmaşıklık matrisi) test seti üzerinde değerlendiren fonksiyonu tanımlayın.

Tahmin Fonksiyonu: Yeni ve tek bir adres çifti için tahmin yapabilen bir fonksiyon ekleyin. Bu fonksiyon, adresi işlemek için dataprocessing.py içindeki fonksiyonları kullanmalıdır.