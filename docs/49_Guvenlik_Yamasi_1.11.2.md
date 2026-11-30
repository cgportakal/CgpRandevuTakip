# 49 — 1.11.2 Güvenlik Yaması: Denetim Raporu Erişimi

**Tarih:** 30.11.2026 · **Sürüm:** 1.11.2 · **Durum:** Yayınlandı · **Tür:** Güvenlik yaması

## 1. Özet

Denetim Kaydı sayfası yalnızca Yönetici rolüne açıkken, Raporlar bölümündeki **Denetim /
aktivite** (`AuditActivity`) raporu oturum açmış tüm rollerden alınabiliyordu. Bu yama,
denetim verisini tek erişim kuralı altında toplar: **yalnızca Yönetici**.

## 2. Etki

| Konu | Ayrıntı |
|---|---|
| Etkilenen veri | Denetim kayıtları: kullanıcı adı, zaman, işlem, varlık türü/kimliği |
| Etkilenen yollar | `GET /v1/reports/kind/AuditActivity`, masaüstü Raporlar, web Raporlar, mobil Raporlar, Excel dışa aktarma |
| Etkilenen roller | Sekreter ve Görüşmeci (yönetici olmayan tüm oturumlar) |
| Etkilenen sürümler | `AuditActivity` raporunun bulunduğu 1.7.0–1.11.1 |
| Etkilenmeyen | Parola/özet, oturum belirteçleri, randevu içeriği; yazma veya silme yetkisi kazanılmıyordu |

Risk: kurum içi bilgi ifşası (kim, ne zaman, hangi işlemi yaptı). Yetki yükseltme veya veri
değiştirme etkisi yoktur.

## 3. Kök neden

`ReportService.GetReportAsync`, `AuditActivity` türünde `AuditLogService` yerine doğrudan
`IAuditLogRepository` kullanıyordu. Rol kontrolü yalnızca `AuditLogService.QueryAsync` içinde
bulunduğu için rapor yolu bu kontrolü atlıyordu. API ucu yalnızca `RequireAuthorization()`
istiyor, masaüstü/web/mobil arayüzleri de rapor türünü tüm rollere gösteriyordu.

## 4. Düzeltme

- `ReportService`: `ReportKind.AuditActivity` yalnızca `ICurrentUser.IsInRole(UserRole.Admin)`
  ise üretiliyor; diğer rollerde `AuditActivity` alanı `null` dönüyor. API ve masaüstü yerel
  yolu aynı servisi kullandığı için kural her iki yolda da geçerli.
- Masaüstü: rapor türü listesine "Denetim" yalnızca yönetici için ekleniyor.
- Web ve mobil: "Denetim" sekmesi/çipi yönetici olmayanlarda gizleniyor.
- Denetim Kaydı sayfası ve `AuditLogService` rol kontrolü değişmedi (zaten yöneticiye kilitliydi).
- Testler: Sekreter ve Görüşmeci için `AuditActivity` sonucunun boş olduğunu doğrulayan 2 vaka.

## 5. Yükseltme

- **Masaüstü:** `v1.11.2` Setup ile güncelleyin (Setup-only sürüm; son portable `1.11.0`).
- **Sunucu/API:** 1.11.2 API ile yeniden yayınlayın. Eski istemciler düzeltilmiş API'ye
  bağlandığında denetim raporu verisi dönmez.
- **Web:** 1.11.2 web derlemesini yayınlayın.
- **Mobil:** API düzeltmesi veri sızıntısını zaten kapatır. Arayüzde "Denetim" çipinin
  gizlenmesi için mobil istemcinin bir sonraki derlemesi gerekir; mobil sürüm numarası bu
  yamada değiştirilmedi (`1.1.0`).
- Yükseltme yapılamıyorsa geçici önlem: yönetici olmayan hesapların oturumlarını kapatın ve
  API'de `/v1/reports/kind/AuditActivity` yolunu ağ/reverse-proxy düzeyinde kısıtlayın.

## 6. Doğrulama

- `dotnet test CgpRandevuTakip.sln -c Release` → **440/440**
- `web`: `next build` → başarılı
- `mobile`: `tsc --noEmit` → başarılı
- CI: `.NET`, Web, Web Playwright, Mobile kontrolleri yeşil.
- Release: [v1.11.2](https://github.com/cgportakal/CgpRandevuTakip/releases/tag/v1.11.2)
  Setup asseti indirildi; `SHA256SUMS.txt` ile eşleşti
  (`5661f0f3c99a9cab04b8494ab89b703df3e43e076cc0c44a6494780062798af2`).
- İlk Release denemesi `installer/CGP-RandevuTakip.iss` içindeki sabit `MyAppVersion` yüzünden
  durdu; `Kurulum-Olustur.ps1` artık `-Version` değerini ISCC'ye `/DMyAppVersion` olarak
  geçiriyor ve `.iss` varsayılanı 1.11.2. Etiket yeniden oluşturulup Release yeşil alındı.

## 7. İlgili dosyalar

- `src/CgpRandevuTakip.Application/Reports/ReportService.cs`
- `src/CgpRandevuTakip.Desktop/ViewModels/ReportsViewModel.cs`
- `web/src/components/ReportsView.tsx`, `web/src/app/page.tsx`
- `mobile/src/screens/ReportsScreen.tsx`, `mobile/App.tsx`
- `tests/CgpRandevuTakip.Tests/Application/ReportServiceTests.cs`
- `docs/02_Gereksinimler.md` (FR-AUD-04), `docs/31_Raporlar.md`
