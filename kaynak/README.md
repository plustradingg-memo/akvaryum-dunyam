# Akvaryum Dünyam

- `index.html`: oyunun tamamı. `resimler/` ve `yazi/` ayrı dosyalardır, gerektikçe iner.
- `stil.css` elle düzenlenmez. `kaynak/stil.css` veya `index.html` içindeki sınıflar değişince depo kökünde yeniden üretin:

      npx tailwindcss@3.4.17 -i kaynak/stil.css -o stil.css --content index.html --minify

  Sonra `index.html` içindeki `stil.css?v=` sayısını artırın.
- Deneme: adresin sonuna `?test` ekleyin. Her şey açık gelir, kayıt asıl oyundan ayrıdır.
