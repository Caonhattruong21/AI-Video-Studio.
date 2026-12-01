AI VIDEO STUDIO - BO CAI DAT PWA VA HUONG DAN APK

1) CAI NHU APP TREN ANDROID (PWA)
- Giai nen ZIP va dua TOAN BO thu muc len mot hosting HTTPS (vi du GitHub Pages hoac hosting web ban dang dung).
- Mo dia chi HTTPS cua thu muc bang Chrome tren Android.
- Mo menu ⋮ > Cai dat ung dung (Install app) hoac Them vao man hinh chinh.
- Xac nhan. Bieu tuong AI Studio se xuat hien tren man hinh.
Luu y: PWA khong cai duoc truc tiep bang cach mo file index.html://; can HTTPS hoac localhost.

2) TAO APK ANDROID
- Sau khi PWA da duoc dua len HTTPS va mo duoc tren dien thoai, mo trang PWABuilder (https://www.pwabuilder.com/) tren may tinh/Chrome.
- Dan URL HTTPS cua ung dung, chay kiem tra manifest/service worker.
- Chon Android va lam theo huong dan de tao goi Android.
- Qua trinh nay can ky ung dung va co the can Android Studio/lenh build theo huong dan cua PWABuilder. ZIP nay CHUA PHAI file APK da ky, vi APK phai duoc build va ky cho goi Android cu the.

3) API KEY VA KET NOI
- Ung dung goi Gemini API truc tiep tu trinh duyet. Can Internet va Gemini API key hop le de tao noi dung/hinh anh AI.
- Khong chia se API key trong APK/PWA cho nguoi khac: khoa luu trong trinh duyet co the bi trich xuat. Neu phat hanh cho nhieu nguoi, nen dung backend rieng de giu khoa.
- Service worker chi cache vo app va file giao dien; tinh nang AI van can Internet.

THANH PHAN
index.html: ung dung goc da chinh sua de dung manifest tinh va dang ky service worker.
manifest.webmanifest: ten, bieu tuong va che do standalone.
sw.js: cache vo ung dung co ban, ho tro mo lai giao dien khi offline.
icons/: bieu tuong 192/512 va maskable.
