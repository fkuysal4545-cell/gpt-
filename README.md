# GPT - ZEL DENEME SAHNE KOLEKSIYONU

Bu depo, `fkuysal4545-cell/-zel-deneme` deposundaki dokuz sahnenin Windows masaustu icin duzenlenmis Python kopyalarini icerir.

## Sahne dosyalari

- `01_kar_ascii_sahnesi.py` — pygame kar sahnesi
- `02_yilbasi_kar_sahnesi.py` — muzik/medya kontrolu entegrasyonlu kar sahnesi
- `03_crimson_eye_3d.py` — Tkinter/Pillow tabanli canli gorsel
- `04_christmas_cat.py` — pygame/Pillow tabanli canli sahne
- `05_ascii_heart_video.py` — ASCII kalp MP4 render
- `06_plush_kitten_video.py` — Plush Kitten MP4 render
- `07_ocean_drive_video.py` — Ocean Drive MP4 render
- `08_ocean_drive_alternative.py` — Ocean Drive alternatif MP4 render
- `09_two_of_us_video.py` — Two of Us MP4 render

## Windows kurulumu

Python 3.11 x64 onerilir. Depo klasorunde PowerShell veya CMD ac:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Her sahneyi depo klasorundeyken su sekilde calistir:

```powershell
.\.venv\Scripts\python.exe .\01_kar_ascii_sahnesi.py
```

Diger dosyalarda da ayni komutta dosya adini degistir. 1-4 canli pencere acan sahnelerdir. 5-9 MP4 dosyasi render eder; render islemi sahnenin suresine gore zaman alabilir. Video dosyalari calisma klasorune yazilir.

## Gerekli gorsel

1 ve 2 numarali sahneler, Python dosyalariyla ayni klasorde `kar.jpg` dosyasini arar. Bu gorsel kaynak depoda bulunmadigi icin kullanici tarafindan eklenmelidir.

## Teknik not

5-9 numarali video scriptleri FFmpeg'i `imageio-ffmpeg` paketinin sagladigi calistirilabilir dosyadan cagiracak sekilde duzenlendi. Boylece Windows PATH uzerinde ayri FFmpeg kurulumu gerektirmez.
