# Nedir

Bu dökümanda camlicakitap.com üzerinde yayında olan satış sisteminin web servisleri hakkında bilgi verilecektir.

# Genel Kurallar

Tüm gönderim isteklerinde `POST` metodu kullanılmaktadır. Cevaplar ise `JSON`formatlıdır.

## Kategori Liste Servisi

Sistemde yer alan kategorileri almak için kullanılır. Kategoriler 2 seviyelidir. Hiyerarşik olarak verilir. Yayınevevleri parametresi isteğe bağlıdır ve tanımlanmazsa tüm kategoriler alınacaktır. Yayınevleri parametresi tanımlanırsa sadece ilgili yayınevlerine göre çalışır.

`POST /kategori/liste`

Parametreler
`yayinevi_ids` Yayınevi numaraları aralarında `,` kullanılarak gönderilir.
Ör: `17,26`
Boş geçilebilir, bu durumda tüm kategoriler listelenir