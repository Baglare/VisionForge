# Project instructions: VisionForge

Görevle ilgili kaynaklardan başla, mevcut mimariyi ve kullanıcı değişikliklerini koru.
Yalnız hızlı, yerel ve hedefli doğrulama yap; çalıştırılmayan kontrolleri belirt.
Commit, push ve pull request işlemlerini uygun yerlerde kendi takdirinle yap; deployment ve uzak servis mutasyonu için sor.
İş bitince (PR birleşti ya da iptal edildi) açtığın worktree'yi ve dalı aynı oturumda temizle; birleşmiş dal GitHub'da da silinir.

## Avenox V3 kapsamı

Bu çalışma alanında `C:\AvenoxBrain\AGENTS.md` içindeki Avenox V3 hafıza protokolünü uygula. İlgili proje bilgisini seçici oku; önemli karar, doğrulanmış gelişme ve anlamlı iş sonucunu V3 note-read/note-edit veya note-create ve receipt yoluyla ek onay istemeden kaydet. Küçük işlemler için kayıt üretme; sırları kaydetme.

## Critical rules

- `biometric-data-local` (`**`, error): Keep face recordings, learned identity data, profiles and seals local and out of Git/public artifacts; do not claim production biometric security.
- `gesture-permission-boundary` (`spell_engine.py`, error): Gesture activation must preserve actual detection, profile permission and cooldown checks; optical flow alone cannot establish palm/two-hand semantics.
- `latest-frame-worker` (`ui/camera_worker.py`, error): Keep camera/CV work outside the Qt UI thread and retain the bounded latest-frame slot rather than accumulating stale frames.
- `static-writable-path-separation` (`runtime_paths.py`, error): Preserve the separation between bundled static resources and writable user data in source and frozen deployments.
- `verified-session-authority` (`auth/**`, error): Only a fully verified session may retain profile permissions during bounded face-loss grace; a different stable identity or expiry invalidates the prior session.
