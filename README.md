# noadgames

Reklamsız oyun oynamak isteyenler için yapılmış, tarayıcıda çalışan mini oyunlar. Reklam yok, kurulum yok, üyelik yok.

Yayın adresi: https://abarow.com/noadgames/

- `index.html`: oyun listesi.
- Her oyun kendi klasöründe tek bir `index.html` dosyasıdır; dış bağımlılığı yoktur.

Site, `abarow-page` deposundaki `noadgames/` klasöründen yayınlanır. Burada yapılan değişiklik oraya kopyalanıp
`bash scripts/deploy.sh` ile yüklenir.
