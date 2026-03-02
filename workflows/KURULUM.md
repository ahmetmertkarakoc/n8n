# YouTube Shorts Otomasyon Kurulum Rehberi

## Gereksinimler

### Raspberry Pi
```bash
# FFmpeg kurulumu (video isleme icin gerekli)
sudo apt update && sudo apt install -y ffmpeg python3

# Test et
ffmpeg -version
python3 --version
```

### API Key'ler

#### 1. OpenAI API Key
1. https://platform.openai.com adresine git
2. API Keys bolumunden yeni key olustur
3. n8n'de: Settings > Credentials > Add Credential > "OpenAI API"
4. API Key'i yapistir

#### 2. Pexels API Key (Ucretsiz)
1. https://www.pexels.com/api/ adresine git
2. Ucretsiz hesap olustur
3. API Key'ini al
4. n8n'de: Settings > Credentials > Add Credential > "Header Auth"
   - Name: `Authorization`
   - Value: `SENIN_PEXELS_API_KEY`

#### 3. YouTube OAuth2
1. https://console.cloud.google.com adresine git
2. Yeni proje olustur (veya mevcut projeyi sec)
3. "YouTube Data API v3" etkinlestir:
   - APIs & Services > Library > "YouTube Data API v3" > Enable
4. OAuth 2.0 kimlik bilgileri olustur:
   - APIs & Services > Credentials > Create Credentials > OAuth 2.0 Client ID
   - Application type: Web application
   - Redirect URI: `http://RASPI_IP:5678/rest/oauth2-credential/callback`
5. n8n'de: Settings > Credentials > Add Credential > "YouTube OAuth2 API"
   - Client ID ve Client Secret'i yapistir
   - "Connect" butonuna tikla ve YouTube hesabinla yetkilendir

## Workflow Import

1. n8n'e giris yap: `http://RASPI_IP:5678`
2. Sol menuden "Workflows" tikla
3. Sag ustte "..." > "Import from File"
4. `youtube-shorts-automation.json` dosyasini sec
5. Import'tan sonra credential'lari bagla:
   - "AI Konu ve Script Uret" node'u > OpenAI API credential sec
   - "Seslendirme (TTS)" node'u > OpenAI API credential sec
   - "Pexels Video Ara" node'u > Header Auth credential sec
   - "YouTube'a Yukle" node'u > YouTube OAuth2 credential sec

## Credential ID'leri Guncelleme

Workflow JSON'daki placeholder ID'leri guncellemelisin:
- `OPENAI_CREDENTIAL_ID` -> n8n'deki OpenAI credential ID'si
- `PEXELS_CREDENTIAL_ID` -> n8n'deki Pexels Header Auth credential ID'si
- `YOUTUBE_CREDENTIAL_ID` -> n8n'deki YouTube OAuth2 credential ID'si

**Not:** n8n'e import ettikten sonra her node'a tiklayip credential'i dropdown'dan secmek yeterli, ID'leri manuel degistirmeye gerek yok.

## Test

1. Workflow'u ac
2. "Execute Workflow" butonuna bas (manuel calistir)
3. Her node'un ciktisini kontrol et
4. Basarili ise sag ustteki toggle ile "Active" yap

## Zamanlama

Varsayilan: Her Pazartesi saat 10:00
Degistirmek icin "Haftalik Zamanlayici" node'una tikla ve istedigin gunu/saati sec.

## Tahmini Maliyet (Haftalik)

| Servis | Maliyet |
|--------|---------|
| OpenAI GPT-4o (script) | ~$0.01-0.03 |
| OpenAI TTS (seslendirme) | ~$0.02-0.05 |
| Pexels (stock video) | Ucretsiz |
| YouTube Upload | Ucretsiz |
| **Toplam** | **~$0.03-0.08/hafta** |

## Sorun Giderme

- **FFmpeg bulunamadi**: `sudo apt install ffmpeg` calistir
- **Pexels video bulunamadi**: Farkli arama kelimeleri icin OpenAI prompt'unu duzenle
- **YouTube upload hatasi**: OAuth token suresi dolmus olabilir, credential'i yeniden bagla
- **Ses dosyasi olusmuyor**: OpenAI API key'ini ve bakiyeni kontrol et
- **Video cok buyuk**: FFmpeg CRF degerini artir (23 -> 28) veya resolution dusur
