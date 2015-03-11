# Nedir

Bu dökümanda camlicakitap.com üzerinde yayında olan satış sisteminin web servisleri hakkında bilgi verilecektir.

# Genel Kurallar

Tüm gönderim isteklerinde `POST` metodu kullanılmaktadır. Cevaplar ise `JSON`formatlıdır.

## Genel Parametreler

Tüm gönderimlerde `hash` isimli parametreyi göndermeniz gerekmektedir. Bu parametre size özel verilmektedir.

## Kategori Liste Servisi

`POST /kategori/liste`

Sistemde yer alan kategorileri almak için kullanılır. Kategoriler 2 seviyelidir. Hiyerarşik olarak verilir. Yayınevevleri parametresi isteğe bağlıdır ve tanımlanmazsa tüm kategoriler alınacaktır. Yayınevleri parametresi tanımlanırsa sadece ilgili yayınevlerine göre çalışır.

### Parametreler
`yayinevi_ids` Yayınevi numaraları aralarında `,` kullanılarak gönderilir.
Ör: `17,26`
Boş geçilebilir, bu durumda tüm kategoriler listelenir

### Sonuç
```
{
    "sonuc": 1,
    "kayitlar": [
        {
            "id": 3,
            "adi": "Dini Kitaplar",
            "radi": "dini-kitaplar",
            "kitap_sayisi": 14,
            "alt_kategoriler": [
                {
                    "id": 58,
                    "adi": "Ahlak-Âdâb-Sohbet",
                    "radi": "ahlak-adab-sohbet",
                    "kitap_sayisi": 5
                },
                {
                    "id": 61,
                    "adi": "Siyer-İslam Tarihi",
                    "radi": "siyer-islam-tarihi",
                    "kitap_sayisi": 8
                }
            ]
        },
        {
            "id": 9,
            "adi": "Tarih - Araştırma",
            "radi": "tarih-arastirma",
            "kitap_sayisi": 5,
            "alt_kategoriler": []
        },
        {
            "id": 25,
            "adi": "Sağlık",
            "radi": "saglik",
            "kitap_sayisi": 1,
            "alt_kategoriler": []
        }
    ]
}
```

## Kategori Detay Servisi

`POST /kategori/detay`

Bir kategoriye ait detayları verir.

### Parametreler
`kategori_id` parametresi gönderilebilir, Ör: `3`

### Sonuç
```
{
    "sonuc": 1,
    "kayit": {
        "id": 3,
        "adi": "Dini Kitaplar",
        "radi": "dini-kitaplar"
    }
}
```

## Kitap Liste Servisi

`POST /kitap/liste`

Kitapların listesini almak için kullanılan servistir.

### Parametreler
 * `yayinevi_ids` Birden fazla yayınevi numarası aralarında `,` kullanılarak berlilenebilir. Zorunlu değildir.
 * `q` Arama kelimesidir. Kitap isimlerinde `%q%` şeklinde arama yapmak için. Zorunlu değildir.
 * `yazar_id` Yazarın kitapları isteniyorsa ilgili yazarın numarası. Zorunlu değildir.
 * `kategori_id` Bir kategoriye ait kitaplar isteniyorsa. Zorunlu değildir.
 * `siralama_key` Bu bilgiye göre sonuçlar sıralanabilir. Boş geçilirse `id` bilgisine göre sıralanır. Olabilecek değerler: `kitap_adi` (kitap adına göre sıralar)
 * `siralama_value` Bu bilgiye göre `a-z` şeklinde ya da `z-a` şeklinde sıralama yapar. Muhtemel değerler: `asc` ya da `desc`
 * `baslangic` Sonuçları sorgularken başlangıç sırası. Varsayılan olarak `0` dır. 
 * `adet` Kaç adet sonuç alınacak. En az `1`, en fazla `100` olabilir.