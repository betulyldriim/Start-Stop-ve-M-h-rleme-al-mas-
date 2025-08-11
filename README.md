1️⃣ Network 1 – Basit Çıkış Kontrolü
%I0.0 ("START") butonuna basıldığında %Q0.0 ("STOP") çıkışı aktif olur.
Basit giriş → çıkış bağlantısını test etmek için eklenmiş.
Mühürleme veya durdurma mantığı yok, sadece doğrudan tetikleme.

2️⃣ Network 2 – Motor için Basit Start-Stop Mantığı
%I0.0 ("START"): Start butonu (NO)
%Q0.0 ("STOP"): Stop butonu (NC olarak düşünülmüş)
%Q0.1 ("MOTOR"): Motor çıkışı
Start butonuna basıldığında ve Stop devredeyken motor çalışır.
Buton bırakıldığında motor durur (mühürleme yok).

3️⃣ Network 3 – Acil Stop ve Mühürleme
%I0.2 ("AcilSTOP"): Acil stop butonu (NC)
%I0.0 ("START"): Start butonu (NO)
%I0.1 ("DUR"): Normal stop butonu (NC)
%Q0.1 ("MOTOR"): Motor çıkışı
Start’a basıldığında motor çalışır ve mühürleme kontağı ile çalışmaya devam eder.
Stop butonuna basıldığında veya acil stop devreye girdiğinde motor durur.
Endüstride standart güvenlikli motor kontrol devresidir.

4️⃣ Network 4 – Set/Reset ile Motor Kontrolü
%I0.0 ("START") → S (Set) komutu ile motoru çalıştırır.
%Q0.0 ("STOP") → R (Reset) komutu ile motoru durdurur.
Mühürleme kontağı kullanılmadan kalıcı kontrol sağlar.

5️⃣ Network 6 – Adreslerle Start-Stop Mühürleme
%I0.0 ("START"), %Q0.0 ("STOP"), %Q0.1 ("MOTOR") adresleri ile mühürleme yapılır.
Start butonuna basıldığında motor çalışır ve kendi kontağıyla mühürlenir.
Stop butonuna basıldığında mühürleme kırılır, motor durur.
Network 3’teki mantığın daha sade hali.

6️⃣ Network 7 – SET/RESET Komutunun Kullanımı
%I0.0 ("START") → S (Set) komutu motoru çalıştırır.

%Q0.0 ("STOP") → R (Reset) komutu motoru durdurur.

Mühürleme mantığı yerine doğrudan S/R komutları ile kontrol yapılır.
