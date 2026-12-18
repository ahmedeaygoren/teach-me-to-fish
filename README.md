# teach-me-to-fish

AI sana balık versin istemiyorsan, balık tutmayı öğretsin istiyorsan: öğrenirken AI'ın çekirdek işi senin yerine yapmasını engelleyen bir Claude agent skill'i.

_A Claude agent skill that keeps you in the driver's seat while learning: the AI guides and reviews, you write the core._

## Neden var?

AI ile bir steganografi projesi yaptım, blog yazısını da AI yazdı. Paylaşmadan önce okudum ve fark ettim: tekniklerin adını biliyordum ama hiçbirini kendi elimle uygulamamıştım. Buna akıcılık yanılsaması (_illusion of fluency_) deniyor: okuması kolay olan şeyi öğrenmiş sanıyorsun, oysa sadece tanıyorsun.

Hikâyenin tamamı burada: **[AI ile Üretmek, Ürettiğini Öğrenmek Demek Değildir](https://ahmedeaygoren.dev/blog/ai-ile-uretmek-ogrenmek-degildir)**

## Ne yapıyor?

Bir projeye başlarken Claude her şeyi yazıp rapor vermek yerine:

1. **Çekirdek ile boilerplate'i ayırır.** Öğrenmek istediğin mekanik çekirdektir, onu sen yazarsın. CLI parsing, logging gibi etrafındaki kısımlar boilerplate'tir, ancak sen isteyince yazılır.
2. **Çekirdeği vermez.** Sadece zihinsel model, spec/doküman işaretçisi, fonksiyon imzası ya da yüksek seviye pseudocode verir.
3. **Küçük bir hedef koyar.** Önce en küçük çalışan PoC, 20-50 satırlık bir kilometre taşı.
4. **Takıldığında hemen cevap vermez.** Önce "ne denedin, tam olarak nerede takıldın?" diye sorar, sonra ipucu merdiveninde bir basamak çıkar: kavram, doküman/komut, pseudocode, hatalı satır.
5. **Bitince senior gibi inceler.** Hatalar, edge case'ler, güvenlik zaafları. Sonra "bunu resmî dokümanla sıfırdan yazabilir misin?" diye sorar.

Kural: istersen yine de cevabı görebilirsin ("kodu göster"), ama önce bir kez neden takıldığını söylemen gerekir. Skill seni zorlamaz, yavaşlatır.

## Kurulum

**Claude Code:** `SKILL.md` dosyasını `~/.claude/skills/teach-me-to-fish/SKILL.md` konumuna koy. (Proje bazında istersen `.claude/skills/teach-me-to-fish/`.)

**Claude.ai:** Skills bölümünden klasörü zip olarak yükleyebilirsin.

Sonra Claude'a şunlardan birini söylemen yeterli: "balık tutmayı öğret", "kodu sen yazma", "mentor modu", "teach me to fish".

## Neyi çözmüyor?

Bu bir kural seti, bir kilit değil. "Bulamadım, sen yap" dersen yapar. Burada seni tutan şey disiplin: bir HTB makinesinde takılınca ilk iş AI'ı açıyorsan ya da yazı yazarken üşenip hemen soruyorsan, skill sadece sürtünmeyi geri getirir. O sürtünmeye dayanmak sana kalıyor.

Test basit: **AI'ı kapat, sıfırdan üretebiliyor musun?**

## Not

Bu skill'in metnini AI ile yazdırdım, ben okuyup gözden geçirdim ve kullanıyorum. Yani evet, aynı tuzağa düşme ihtimali var :) Önerisi, düzeltmesi olan issue/PR açabilir.
