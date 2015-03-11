# Nedir

Bu dökümanda camlicakitap.com üzerinde yayında olan satış sisteminin web servisleri hakkında bilgi verilecektir.

# Genel Kurallar

Tüm gönderim isteklerinde `POST` metodu kullanılmaktadır. Cevaplar ise `JSON`formatlıdır.

## Kategori Liste Servisi

Sistemde yer alan kategorileri almak için kullanılır. Kategoriler 2 seviyelidir. Hiyerarşik olarak verilir. Yayınevi parametresi isteğe bağlıdır ve tanımlanmazsa tüm kategoriler alınacaktır. Yayınevi tanımlan