# Yeni blog yazısı ekleme

1. GitHub'da `_posts` klasörünü açın, **Add file > Create new file** seçin.
2. Dosya adını `YIL-AY-GÜN-kisa-baslik.md` biçiminde yazın. Örnek: `2027-01-15-icc-nasil-yorumlanir.md`. Yalnızca küçük harf, rakam ve tire kullanın, Türkçe karakter kullanmayın. Yazının adresi bu addan oluşur, paylaştıktan sonra değiştirmeyin.
3. Aşağıdaki kalıplardan birini yapıştırıp doldurun.
4. **Commit changes** deyin. Yazı birkaç dakika içinde sitede görünür.

## Normal yazı

```
---
title: "Yazının başlığı"
description: "Listede, Google'da ve paylaşımda görünecek bir iki cümle."
kategori: Metodoloji
---
Yazının ilk paragrafı. Paragraflar arasında bir boş satır bırakın.

## Ara başlık

- Madde
- **kalın**, *italik*, [bağlantı](https://adres)

![Resmin açıklaması](resim.jpg)
```

Resimleri `blog` klasörüne yükleyin.

## Makalenize bağlı yazı

Yukarıdakinin aynısı, yalnızca üst kısma makalenin DOI'sini ekleyin:

```
makale: 10.1007/s40279-026-02395-7
```

Bu satır, yazının altına "Bu makaleye atıf yapın" kutusunu, Yayınlar listesine de "Yazıyı oku" bağlantısını ekler. Yeni bir makalenin künyesi kutuda çıkmıyorsa `_data/makaleler.json` dosyasına eklenmesi gerekir. Eklenmemişse kutuda yalnızca DOI görünür.

## İsteğe bağlı satırlar

- `published: false` : Yazıyı taslak yapar, sitede hiç görünmez. Yayına almak için bu satırı silin.
- `dil: en` : Yazı İngilizceyse ekleyin.
- `ceviri: obur-dosyanin-adi` : Yazının iki dilde sürümü varsa her iki dosyaya da ötekinin adını, tarihsiz ve uzantısız yazın.
- `gorsel: blog/resim.jpg` : Paylaşımda görünecek görsel (1200 x 630). Yazmazsanız genel görsel kullanılır.
