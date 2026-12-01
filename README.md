# Kripto Qrafik Analizatoru — Android APK Layihəsi

Bu layihə aşağıdakı bütün modulları özündə birləşdirir:
1. **Canlı Birja Analizi:** Binance API-dən real vaxtda OHLCV şamlarını çəkir, **EMA20/EMA50**, **RSI**, **MACD** və **Bollinger Bands** hesablayır.
2. **Dəstək və Müqavimət Səviyyələri:** Son şamların lokal minimum/maksimumlarına görə avtomatik dəstək və müqavimət xətlərini tapır.
3. **Backtest (Tarixi Test):** Son 200 şam üzərində alqoritmin keçmiş siqnallarının neçə faiz dəqiq çıxdığını (**Win-Rate %**) hesablayır.
4. **Şəkildən Qrafik Oxuma (OpenCV):** Qalereyadan seçilən qrafik ekran görüntüsündəki (PNG/JPG) yaşıl/qırmızı şam sıxlığını və trend meylini analiz edir.

---

## APK Faylını Necə Çıxarmaq Olar?

### Üsul 1: GitHub Actions ilə (Kompüterə heç nə yükləmədən, 100% pulsuz)
1. GitHub-da yeni boş bir **Repository** yaradın (məsələn: `kripto-analizator`).
2. Bu arxivdəki bütün faylları (`main.py`, `analyzer.py`, `buildozer.spec` və `.github/workflows/build_apk.yml`) həmin repository-yə yükləyin.
3. GitHub-da **Actions** bölməsinə keçin — avtomatik olaraq `.apk` yığılmağa başlayacaq (~10-15 dəqiqə çəkir).
4. Proses bitdikdə **Artifacts** bölməsindən `kripto-analizator-apk` faylını endirib Android telefonunuza quraşdırın.

### Üsul 2: Linux / WSL Terminalında Lokal Olaraq
```bash
pip install buildozer cython==0.29.36
buildozer -v android debug
```
Hazır `.apk` faylı `bin/` qovluğunda yaranacaq.
